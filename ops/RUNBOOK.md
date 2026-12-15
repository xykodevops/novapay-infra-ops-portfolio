> Versão sanitizada para portfólio: IDs de instância e security group, IP público e conta AWS substituídos por placeholders. Ambiente de laboratório de uma empresa fictícia.

# Runbook NovaPay - Infra & Operations

Uma ficha por problema, para quem nunca viu a NovaPay: região `us-east-2`, servidor `novapay-payouts-legacy` (`<instance-id>`) só via SSM Run Command (nunca SSH), evidências em `ops/INVENTORY.md`.
Nada aqui foi executado: as correções são planos, e nada se corrige sem o OK de quem aprova (linha "Chamar"); nunca mostre senhas/tokens, e `novapay reset`/`destroy`/`handover` só o humano digita.
Ligar o servidor (`novapay legacy start`) já muda estado: precisa de OK e não se faz perto das 18:00 CST. O SSM guarda a saída de cada comando: conte antes com `grep -c` e mostre só uma lista branca (data, `po_...`, `amount_cents`); o filtro `grep -v -i -e pass -e secret -e token -e key` é incompleto (deixa passar `auth`, `bearer`, `credential`, `usuario:senha@`), então arquivo com segredo de preferência não se exibe. Toda cópia (`.bak`, `.gz`, histórico) fica com dono root e `chmod 600`, com a data para apagar registrada no ticket.

## Ficha 1 - Disco

Sintoma: status page `[amber] Legacy server  Disk 93% full` (alarme `novapay-legacy-disk-high` só dispara em 97% e não avisa ninguém).

Confirmar: com OK para ligar o servidor (muda estado; não perto das 18:00 CST), rode `novapay legacy start` e, via SSM Run Command (`AWS-RunShellScript`), só leitura:
```
df -h
sudo du -xh /var/log --max-depth=2 2>/dev/null | sort -h | tail -10
sudo ls -lah /var/log/novapay
ls -la /etc/logrotate.d
sudo cat /etc/cron.d/novapay-debug
aws cloudwatch describe-alarms --alarm-names novapay-legacy-disk-high --region us-east-2
```
Esperado no problema: `/` em ~93%, `payouts-debug.log` com GBs, nenhuma regra de logrotate para `/var/log/novapay`, cron `novapay-debug` a cada 10 min.

Correção segura: (depois do OK; o servidor desliga após 30 min parado, faça tudo numa sessão)
1. Desativar o cron de DEBUG sem apagar: `sudo cp /etc/cron.d/novapay-debug /root/novapay-debug.bak && sudo chmod 600 /root/novapay-debug.bak`, comentar a linha (`sudo sed -i 's/^\*\/10/#*\/10/' /etc/cron.d/novapay-debug`) e, na mesma sessão, `sudo grep -H -v "^#" /etc/cron.d/novapay-debug` tem que sair vazio; se não sair, pare. Desfazer: `sudo cp /root/novapay-debug.bak /etc/cron.d/novapay-debug`.
2. Uma cópia só do log (ela já contém o histórico de repasses, prova da Ficha 2). Antes, `df -h /` e estime o tamanho comprimido: `sudo head -c 100M /var/log/novapay/payouts-debug.log | gzip -c | wc -c`, vezes ~55 para 5.5 GB. De preferência fora do disco do servidor, no bucket privado: `sudo gzip -c /var/log/novapay/payouts-debug.log | aws s3 cp - s3://novapay-backups-<account-id>/legacy-logs/payouts-debug-<data>.log.gz --sse AES256 --region us-east-2` (precisa do `s3:PutObject` da Ficha 4, passo 5). Só se não der: `/root/payouts-debug-<data>.log.gz`, se a estimativa couber com folga, e depois `sudo chmod 600`. Confira o tamanho (`aws s3 ls` de fora, ou `ls -lh`) e registre no ticket a data para apagar. Desfazer: apagar a cópia.
3. Esvaziar o log sem apagar o arquivo: `sudo truncate -s 0 /var/log/novapay/payouts-debug.log`. Não rode perto das 18:00 CST. Desfazer: não devolva os GBs ao mesmo disco; restaure só se for necessário, a partir da cópia do passo 2 e fora do `/` do servidor.
4. Criar `/etc/logrotate.d/novapay` para `/var/log/novapay/*.log` (daily, rotate 7, compress, missingok, notifempty, copytruncate) e testar com `sudo logrotate -d /etc/logrotate.d/novapay`. Desfazer: `sudo rm /etc/logrotate.d/novapay`.
5. Alarme `novapay-legacy-disk-high` (depende do tópico SNS da Ficha 5, passo 1: faça-o antes). No seu computador, salve `aws cloudwatch describe-alarms --alarm-names novapay-legacy-disk-high --region us-east-2 --query "MetricAlarms[0]" > antes.json`, monte o `put-metric-alarm` com os campos de configuração desse JSON, mudando só `Threshold` para 80 e `AlarmActions` para `<ARN do tópico SNS do on-call>`; salve `depois.json` do mesmo jeito e compare com `diff antes.json depois.json` (só essas duas mudanças, fora estado e datas). Desfazer: `put-metric-alarm` com os valores do `antes.json` (97, `AlarmActions` vazio).

Conferir: `df -h` mostra `/` bem abaixo de 80%; `sudo ls -lah /var/log/novapay` mostra o log pequeno; a cópia do passo 2 existe (no bucket, ou em `/root` com `-rw-------` root); 20 min depois o log não cresceu com linhas `DEBUG payouts poll`; `aws cloudwatch describe-alarms --alarm-names novapay-legacy-disk-high --region us-east-2` mostra `Threshold 80.0` e o ARN em `AlarmActions`. A linha `[amber] Legacy server  Disk 93% full` deve mudar para o novo percentual (verde).

Chamar: Priya Raman (servidor legado, alarmes, logs).

## Ficha 2 - Repasses em dobro

Sintoma: status page `[RED] Payouts  Bean & Bloom was paid twice on 7 evenings`.

Confirmar: com OK para ligar o servidor (muda estado; não perto das 18:00 CST), rode `novapay legacy start` e, via SSM Run Command, só leitura (contagem antes, depois lista branca):
```
ls -la /etc/cron.d/
sudo grep -H -v "^#" /etc/cron.d/*
sudo grep -a -c "payouts response" /var/log/novapay/payouts-debug.log
sudo grep -a "payouts response" /var/log/novapay/payouts-debug.log | grep -o -E "[0-9]{4}-[0-9]{2}-[0-9]{2}|po_[A-Za-z0-9]+|amount_cents[^0-9]*[0-9]+"
```
Esperado no problema: `novapay-payouts` e `payouts-old` com `0 18 * * *` rodando o mesmo `/opt/novapay/payouts.py`; duas respostas por noite com IDs `po_...` diferentes e o mesmo `amount_cents` (valores sempre em centavos). Se a Ficha 1 já limpou o log, use a cópia `.gz` da Ficha 1 com `zgrep -a` e o mesmo filtro.

Correção segura: (depois do OK; antes das 18:00 CST, o fuso do servidor)
1. Copiar o cron duplicado: `sudo cp /etc/cron.d/payouts-old /root/payouts-old.bak && sudo chmod 600 /root/payouts-old.bak`. Desfazer: nada muda.
2. Comentar a linha (não apagar o arquivo): `sudo sed -i 's/^0 18/#0 18/' /etc/cron.d/payouts-old` e, na mesma sessão, `sudo grep -H -v "^#" /etc/cron.d/payouts-old` tem que sair vazio; se não sair, pare. Fica só `novapay-payouts`. Desfazer: `sudo cp /root/payouts-old.bak /etc/cron.d/payouts-old`.
3. Conferir que `novapay-payouts` continua intacto: `sudo grep -H -v "^#" /etc/cron.d/novapay-payouts`. Desfazer: não muda nada.
4. NÃO estornar nem corrigir os repasses já duplicados neste runbook: levar a lista da lista branca acima (data, ID `po_...`, `amount_cents`) para Mei Chen.

Conferir: no dia seguinte, depois das 18:00 CST, rode os dois comandos de `payouts response` acima e `sudo grep -a "payouts start" /var/log/novapay/payouts-debug.log | grep -o -E "[0-9]{4}-[0-9]{2}-[0-9]{2}|cron-file [^ ]+"`, e veja para a data só uma execução (`cron-file /etc/cron.d/novapay-payouts`) e um único `po_...`. A linha `[RED] Payouts  Bean & Bloom was paid twice on 7 evenings` deve parar de crescer (o número de noites não aumenta); ela só deve ficar verde depois que Mei Chen tratar os pagamentos já duplicados.

Chamar: Mei Chen e Priya Raman para desligar o cron duplicado (mexe em repasses); conferir/corrigir os pagamentos já duplicados (inclusive consultar o ledger DynamoDB `novapay-ledger` e a tabela de repasses `novapay-payouts`) é só com Mei Chen.

## Ficha 3 - Portas abertas

Sintoma: status page `[RED] Security  3 security problems` (página de admin `http://<public-ip>:8081` aberta para a internet; SSH 22 aberto para 0.0.0.0/0 com `PermitRootLogin yes`).

Confirmar: com OK para ligar o servidor (muda estado; não perto das 18:00 CST), rode `novapay legacy start` e, via SSM Run Command, só leitura:
```
sudo ss -tlnp
sudo sshd -T | grep -e permitrootlogin -e passwordauthentication -e "^port"
systemctl status novapay-admin
aws ec2 describe-security-groups --group-ids <sg-id> --region us-east-2
```
De fora (só cabeçalhos, sem senha): `curl -s -o /dev/null -D - http://<public-ip>:8081/` responde `401 Unauthorized`. Não abra `/opt/novapay/admin.py` nem `/etc/novapay/payouts.conf` na tela: estes arquivos contêm senha/token.

Correção segura: (depois do OK; o SSM não precisa de porta de entrada)
1. Salvar o estado atual: guardar a saída do `describe-security-groups` acima no ticket. Desfazer: não muda nada.
2. Fechar a 8081: `aws ec2 revoke-security-group-ingress --group-id <sg-id> --protocol tcp --port 8081 --cidr 0.0.0.0/0 --region us-east-2`. Desfazer: nunca reabrir `0.0.0.0/0`; só `authorize-security-group-ingress` na 8081 para `<CIDR aprovado por Sam Okafor>`.
3. Fechar a 22: o mesmo comando com `--port 22`. Não apague o security group. Desfazer: idem, só para `<CIDR aprovado por Sam Okafor>`, nunca `0.0.0.0/0`.
4. Parar a página de admin: antes, confirmar com Priya Raman quem usa a página e avisar essas pessoas; depois `sudo systemctl disable --now novapay-admin`. Desfazer: `sudo systemctl enable --now novapay-admin`.
5. SSH (o acesso é só pelo SSM): `sudo cp /etc/ssh/sshd_config /root/sshd_config.bak && sudo chmod 600 /root/sshd_config.bak`, deixar explícito no `sshd_config` `PermitRootLogin no` e `PasswordAuthentication no` (hoje o `sshd -T` já dá `passwordauthentication no` pelo padrão; a linha garante isso), testar com `sudo sshd -t` e só então `sudo systemctl reload sshd`. Se o `sshd -T` não mudar, veja `/etc/ssh/sshd_config.d/` (vale o primeiro valor lido). Desfazer: só com OK de Sam Okafor (o `.bak` volta `PermitRootLogin yes`): copiar o `.bak` de volta, `sudo sshd -t` e `reload`.
6. Trocar a senha do admin e o token da API (`LEGACY_TOKEN`): suponha que vazaram (senha fixa no código de uma página pública; token em texto puro na `novapay-api`). Dono: Sam Okafor, com Mei Chen (o token é usado pelos repasses das 18:00 e pela `novapay-api`); prazo `<data>`, registrado no ticket. Tem plano próprio; não execute neste runbook.

Conferir: `describe-security-groups` sem regras de entrada 22/8081 de `0.0.0.0/0`; `sudo ss -tlnp` sem `:8081`; `sudo sshd -T` mostra `permitrootlogin no` e `passwordauthentication no`; `curl -s -m 5 -o /dev/null -D - http://<public-ip>:8081/` dá timeout; SSM continua `Online` (`aws ssm describe-instance-information --region us-east-2`). A linha `[RED] Security  3 security problems` deve cair para 1 problema (o bucket de recibos público, fora desta ficha).

Chamar: Sam Okafor e Priya Raman; Mei Chen na troca do `LEGACY_TOKEN` (mexe nos repasses).

## Ficha 4 - Backups

Sintoma: status page `[RED] Data  Last payouts backup 43 days ago`.

Confirmar: com OK para ligar o servidor (muda estado; não perto das 18:00 CST), rode `novapay legacy start` e, via SSM Run Command, só leitura:
```
sudo grep -n -v -i -e pass -e secret -e token -e key -e pwd -e auth -e bearer -e credential -e "@" /opt/novapay/backup.sh
sudo grep -H -v "^#" /etc/cron.d/novapay-backup
sudo ls -la /var/lib/novapay-payouts-db
sudo ls -la /var/backups/novapay
aws s3api list-objects-v2 --bucket novapay-backups-<account-id> --region us-east-2
aws s3api get-public-access-block --bucket novapay-backups-<account-id> --region us-east-2
```
Esperado no problema: pasta de origem não existe (script sai com 0 sem fazer nada), destino `novapay-backups-old` não existe, erros jogados em `/dev/null`, bucket `novapay-backups-<account-id>` vazio, último tar local de 01/11/2026.

Correção segura: (depois do OK)
1. Descobrir onde estão hoje os dados de repasses (não sabemos): perguntar a Mei Chen. Não exiba `/opt/novapay/payouts.py` (tem linha com segredo); no máximo a lista branca de caminhos `sudo grep -o -E "/(var|opt|srv|data)/[A-Za-z0-9_./-]+" /opt/novapay/payouts.py`. Sem a pasta real, pare aqui. Desfazer: não muda nada.
2. Copiar o script: `sudo cp /opt/novapay/backup.sh /root/backup.sh.bak && sudo chmod 600 /root/backup.sh.bak`. Desfazer: nada muda.
3. Editar `backup.sh`: origem = `<pasta real dos dados de repasses>`, destino = `s3://novapay-backups-<account-id>/`, adicionar `set -euo pipefail`, tirar `2>/dev/null` e o `|| exit 0` (falha tem que dar código diferente de 0). Desfazer: `sudo cp /root/backup.sh.bak /opt/novapay/backup.sh`.
4. No cron `novapay-backup`, trocar `>/dev/null 2>&1` por `>> /var/log/novapay/backup.log 2>&1` (copie antes para `/root/novapay-backup.bak`, com `chmod 600`). Desfazer: copiar o `.bak` de volta.
5. Política do bucket, com Sam Okafor: a role do servidor (`<role do servidor>`) só tem `s3:PutObject` em `arn:aws:s3:::novapay-backups-<account-id>/<prefixo>/*` (mais o prefixo `legacy-logs/` se a Ficha 1 usar), sem `s3:GetObject` nem `s3:DeleteObject`; Block Public Access ligado, criptografia SSE padrão e versionamento ligados. Desfazer: conforme o plano de Sam, nunca abrindo o bucket ao público.
6. Rodar uma vez à mão: `sudo /opt/novapay/backup.sh; echo "saida=$?"`. Desfazer: o servidor não apaga; quem tem permissão apaga o objeto de teste, se for preciso.
7. Testar a restauração fora do servidor (ele não tem `s3:GetObject`, e não use o `/tmp` dele com o disco cheio): baixar o tar para `<pasta temporária fora do servidor>`, listar com `tar tzf` e apagar o tar logo em seguida (não restaurar por cima dos dados reais).
8. (Opcional, custo mensal: Rachel Kim) regra de ciclo de vida no bucket e alarme de "backup com mais de 1 dia".

Conferir: `aws s3api list-objects-v2 --bucket novapay-backups-<account-id> --region us-east-2` mostra `payouts-<data de hoje>.tar.gz` com tamanho coerente; `saida=0` no passo 6; `tar tzf` lista os arquivos esperados e o tar de teste já foi apagado; `get-public-access-block` e `get-bucket-versioning` (com `--region us-east-2`) mostram tudo `true` e `Enabled`; no dia seguinte há um novo objeto das 02:00 CST. A linha `[RED] Data  Last payouts backup 43 days ago` deve mostrar backup de hoje.

Chamar: Priya Raman, com Sam Okafor (bucket de backup privado e acessos) e Rachel Kim (custo mensal do armazenamento); Mei Chen avisada.

## Ficha 5 - Alarme da API

Sintoma: status page `[amber] Checkout  Checkout works, but nobody is told if it breaks`.

Confirmar: só leitura, sem ligar o servidor (é Lambda):
```
aws cloudwatch describe-alarms --region us-east-2
aws lambda get-function-configuration --function-name novapay-api --region us-east-2 --query "{T:Timeout,M:MemorySize,R:Runtime}"
aws cloudwatch get-metric-statistics --namespace AWS/Lambda --metric-name Errors --dimensions Name=FunctionName,Value=novapay-api --start-time <24h atrás> --end-time <agora> --period 3600 --statistics Sum --region us-east-2
aws logs filter-log-events --log-group-name /aws/lambda/novapay-api --filter-pattern "Task timed out" --start-time <epoch ms 24h atrás> --region us-east-2
```
Esperado no problema: nenhum alarme com namespace `AWS/Lambda` para `novapay-api`, e os alarmes existentes com `AlarmActions` vazio. Não imprima as variáveis de ambiente da função (há um token); a `--query` acima evita isso.

Correção segura: (depois do OK; tudo com tags `project=novapay` e `managed-by=hand`)
1. Criar o tópico SNS `<novapay-nome-do-topico>` e assinar o e-mail do on-call `<e-mail do on-call>`; a pessoa confirma o e-mail. Desfazer: `aws sns delete-topic`.
2. Criar 3 alarmes para `novapay-api` com nome começando por `novapay-api-` e `AlarmActions` = ARN do tópico: Errors Sum maior ou igual a 1 em 5 min; Throttles Sum maior ou igual a 1 em 5 min; Duration p99 acima de 10000 ms (o timeout é 15 s). Desfazer: `aws cloudwatch delete-alarms --alarm-names <nomes criados>`.
3. Ligar os alarmes existentes `novapay-*` ao tópico, um por vez: salvar o JSON do `describe-alarms` de cada um (`antes.json`), montar o `put-metric-alarm` com os campos de configuração desse JSON, só adicionando `AlarmActions`, e comparar com o `depois.json` (`diff`). Desfazer: `put-metric-alarm` com o `antes.json` (`AlarmActions` vazio).
4. Testar o aviso (o e-mail é um aviso real: avise o on-call antes): `aws cloudwatch set-alarm-state --alarm-name <um dos alarmes novos> --state-value ALARM --state-reason "teste runbook" --region us-east-2`. Desfazer: volta sozinho ao estado real na próxima avaliação.

Conferir: `aws cloudwatch describe-alarms --alarm-name-prefix novapay-api --region us-east-2` mostra os 3 alarmes em `OK` com o ARN em `AlarmActions`; o e-mail do teste do passo 4 chegou ao on-call. A linha `[amber] Checkout  Checkout works, but nobody is told if it breaks` deve ficar verde.

Chamar: Priya Raman; Rachel Kim se o custo de SNS/alarmes for recorrente.
