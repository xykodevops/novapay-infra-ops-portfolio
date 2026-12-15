> Versão sanitizada para portfólio: IDs de instância e security group, IP público e conta AWS substituídos por placeholders. Ambiente de laboratório de uma empresa fictícia.

# Inventário NovaPay (somente leitura) - 2026-12-15

Escopo: só recursos NovaPay, região **us-east-2** (onde a stack existe; `novapay status` imprime "us-east-1" como texto fixo).
Nenhuma mudança foi feita; a única ação que alterou estado foi `novapay legacy start` (ligar o servidor).

Como os comandos foram rodados:
- AWS: helper somente-leitura `npaws.py call <serviço> <método> '<json>'` (equivale ao `aws <serviço> <método>`).
- Servidor: `npaws.py ssm <instance-id> '<comando>'` (SSM Run Command; nunca SSH).

Recurso inspecionado:

| Item | Valor |
|---|---|
| Instância | `novapay-payouts-legacy`, `<instance-id>`, t4g.micro, Amazon Linux 2023, tags `project=novapay`, `managed-by=hand` |
| Security group | `<sg-id>` (`novapay-legacy-sg`) |
| SSM | `describe_instance_information` → `PingStatus: Online`, agente 3.3.5828.0 |
| Fuso do servidor | CST (UTC-6), visto em `systemctl list-timers` |
| Função | `novapay-api` (Lambda) |

**Limitações desta verificação**
- `timedatectl` foi recusado pelo helper; o fuso (CST) veio de `systemctl list-timers`.
- O helper recusa `|` mesmo dentro de aspas; os filtros foram feitos com `grep -e ... -e ...`.
- `/etc/novapay/payouts.conf` não foi aberto (deve conter o token da API). As linhas com palavras de segredo em `report.sh` (2) e `payouts.py` (1) não foram exibidas.
- O ledger da API (DynamoDB `novapay-ledger`) e a tabela de repasses (DynamoDB `novapay-payouts`) não foram consultados; por isso as 7 noites da status page não foram conferidas uma a uma.

---

## Finding 1 - Disk

**Comandos**
```
ssm: df -h
ssm: sudo du -xh / --max-depth=2 2>/dev/null | sort -h | tail -20
ssm: sudo du -xh /var/log --max-depth=2 2>/dev/null | sort -h | tail -10
ssm: sudo ls -lah /var/log/novapay
ssm: ls -la /etc/logrotate.d
call cloudwatch describe_alarms '{}'
```

**Evidência**
```
/dev/nvme0n1p1    8.0G  7.4G  608M  93% /
5.6G	/var/log
5.5G	/var/log/novapay
-rw-r--r--.  1 root root 5.5G Dec 14 18:20 payouts-debug.log
/etc/logrotate.d: btmp chrony dnf psacct sssd wtmp      (nenhuma regra para /var/log/novapay)
/etc/cron.d/novapay-debug:*/10 * * * * root for i in $(seq 1 40); do echo "... DEBUG payouts poll ledger=ok queue=0 ..."; done >> /var/log/novapay/payouts-debug.log
novapay-legacy-disk-high OK NovaPay/Legacy DiskUsedPercent ... Threshold 97.0  AlarmActions []
```
Conteúdo do log: linhas repetidas `DEBUG payouts poll ledger=ok queue=0 retry=0 conn=keepalive` (sem segredos).

**O que significa para a NovaPay**
O disco raiz de 8 GB está 93% cheio, e quase tudo é um único arquivo: `/var/log/novapay/payouts-debug.log` (5.5 GB).
Ele cresce sem parar porque o cron `novapay-debug` grava 40 linhas de DEBUG inúteis a cada 10 minutos e o
logrotate não tem regra para esse arquivo. Quando o disco encher, o `payouts.py` das 18:00 (que também grava nesse
log) e o resto do sistema podem falhar: **os merchants podem não ser pagos.** O alarme `novapay-legacy-disk-high`
só dispara em 97% e não tem ação (ninguém é avisado).
Não verificado: a taxa real de crescimento por dia (o arquivo já veio grande; só medimos o tamanho atual).

**Recomendação (só texto, nada foi feito)**
Desligar o cron `novapay-debug`; criar regra de logrotate para `/var/log/novapay/*.log` (diária, compressão, poucas
cópias); depois de OK, truncar o arquivo atual. Baixar o alarme de disco para ~80% e ligar a um tópico SNS.
Aprovação: Priya Raman.

---

## Finding 2 - Timers

**Comandos**
```
ssm: ls -la /etc/cron.d/
ssm: sudo grep -H -v "^#" /etc/cron.d/*
ssm: systemctl list-timers --all
ssm: sudo crontab -l
ssm: sudo grep -a -e "payouts start" -e "payouts response" -e "ERROR" /var/log/novapay/payouts-debug.log
```

**Evidência**
```
/etc/cron.d/novapay-payouts:0 18 * * * root /usr/bin/python3 /opt/novapay/payouts.py --cron-file /etc/cron.d/novapay-payouts >> /var/log/novapay/payouts-debug.log 2>&1
/etc/cron.d/payouts-old:    0 18 * * * root /usr/bin/python3 /opt/novapay/payouts.py --cron-file /etc/cron.d/payouts-old    >> /var/log/novapay/payouts-debug.log 2>&1
/etc/cron.d/novapay-backup: 0 2 * * * root /opt/novapay/backup.sh >/dev/null 2>&1
/etc/cron.d/novapay-debug:  */10 * * * * root ... >> /var/log/novapay/payouts-debug.log
/etc/cron.d/novapay-report: */5 * * * * root /opt/novapay/report.sh >/dev/null 2>&1
sudo crontab -l → "no crontab for root"
systemctl list-timers: só timers do sistema (logrotate, sysstat, fstrim, tmpfiles, motd, refresh-policy-routes); nenhum da NovaPay
```
Histórico do log (cada execução gera um payout com ID diferente e o mesmo valor):
```
2026-12-11 payouts-old     po_1tLb20CqU1ja amount_cents 27342 | novapay-payouts po_1rW4oABixlPL amount_cents 27342
2026-12-12 novapay-payouts po_c62OiETfXUiZ amount_cents 36650 | payouts-old     po_6M7WBymp5KrI amount_cents 36650
2026-12-13 payouts-old     po_CeGKsonyo5yy amount_cents 31689 | novapay-payouts po_rXaFFbpGKSA8 amount_cents 31689
2026-12-14 novapay-payouts po_zuyhV7opxSAs amount_cents 33164 | payouts-old     po_oSOwPbMKHAKE amount_cents 33164
grep -c "payouts response" → 8   (4 noites x 2 execuções)
```
Todas com `"merchant_id": "bean-and-bloom"`, `"run_by": "legacy-cron"`.

**O que significa para a NovaPay**
Dois arquivos de cron (`novapay-payouts` e `payouts-old`) rodam o mesmo `payouts.py` às 18:00, e a API aceita os
dois: **a Bean & Bloom recebe o repasse duas vezes por noite.** É dinheiro saindo em dobro.
No log do servidor há prova de 4 noites (11 a 14/12). A status page diz "7 evenings"; as outras 3 noites
**não foram verificadas** aqui (não estão neste log; provavelmente estão só no ledger da API, que não foi consultado).

**Recomendação (só texto)**
Desativar `payouts-old` (mover para fora do `/etc/cron.d`, guardando cópia para desfazer) antes das 18:00 CST;
verificar no dia seguinte um único `payouts start` e um único payout. A lista dos payouts duplicados e a
recuperação do dinheiro tocam em dinheiro: aprovação de Mei Chen (Payments), além de Priya Raman para o servidor.
Longo prazo: idempotência na API (uma chave por merchant+data).

---

## Finding 3 - Open doors

**Comandos**
```
ssm: sudo ss -tlnp
ssm: sudo sshd -T   (filtrado para permitrootlogin / passwordauthentication / port)
ssm: systemctl status novapay-admin
ssm: sudo grep -n -v -i -e pass -e secret -e token -e key -e pwd /opt/novapay/admin.py
call ec2 describe_security_groups '{"GroupIds":["<sg-id>"]}'
```

**Evidência**
```
LISTEN 0.0.0.0:8081  users:(("python3",pid=1829,fd=3))
LISTEN 0.0.0.0:22    users:(("sshd",pid=1966,fd=7))
LISTEN    [::]:22    users:(("sshd",pid=1966,fd=8))

novapay-admin.service - NovaPay old admin page ... enabled ... active (running)
  └─1829 /usr/bin/python3 /opt/novapay/admin.py

port 22
permitrootlogin yes
passwordauthentication no

SG novapay-legacy-sg IpPermissions:
  tcp 22   0.0.0.0/0  "ssh"
  tcp 8081 0.0.0.0/0  "admin"
  egress: all  0.0.0.0/0
```
`admin.py` (lido, credenciais não copiadas): página "NovaPay Admin (old)" em `0.0.0.0:8081`, HTTP sem TLS,
Basic Auth com **usuário/senha padrão fixos no código** (`***:***`), mostra a conta bancária de repasse (mascarada)
e tem um formulário "Change payout account".

Página de admin: **`http://<public-ip>:8081`**

Resposta HTTP vista da internet (HQ, só leitura):
```
$ curl -sI http://<public-ip>:8081/
HTTP/1.0 501 Unsupported method ('HEAD')
Server: BaseHTTP/0.6 Python/3.9.25

$ curl -s -o /dev/null -D - http://<public-ip>:8081/     (GET, só cabeçalhos)
HTTP/1.0 401 Unauthorized
Server: BaseHTTP/0.6 Python/3.9.25
WWW-Authenticate: Basic realm="NovaPay Admin"
```
A página responde para qualquer um na internet e pede só Basic Auth (sem TLS), num servidor HTTP de teste do
Python 3.9.

**O que significa para a NovaPay**
Três problemas de segurança; as duas portas (8081 e 22) estão abertas para a internet inteira (0.0.0.0/0):
1. **Página de admin na 8081**: qualquer pessoa na internet chega nela; a senha é trivial e está no código, sem
   HTTPS. A página oferece trocar a conta bancária de repasse: alguém de fora pode **desviar o dinheiro dos merchants**.
2. **SSH (22) aberto para o mundo**, mas o time usa só SSM, então essa porta não é necessária.
3. **`PermitRootLogin yes`**: login direto como root via SSH é permitido (senha desligada, só chave; mesmo assim é
   contra a boa prática).

O arquivo `/opt/novapay/admin.py` contém uma senha; `/etc/novapay/payouts.conf` provavelmente contém o token da
API (não foi aberto). Essas credenciais devem ser trocadas.

**Recomendação (só texto)**
Remover as regras 22 e 8081 de 0.0.0.0/0 do SG (o SSM não precisa de porta de entrada); parar e desabilitar
`novapay-admin`; `PermitRootLogin no`; trocar a senha do admin e o token. Aprovação: Sam Okafor (Security) e
Priya Raman.

---

## Finding 4 - Backups

**Comandos**
```
ssm: sudo grep -n -v -i -e pass -e secret -e token -e key -e pwd /opt/novapay/backup.sh
ssm: sudo ls -la /var/lib/novapay-payouts-db
ssm: sudo ls -la /var/backups/novapay
call sts get_caller_identity '{}'
call s3 list_objects_v2 '{"Bucket":"novapay-backups-<account-id>"}'
call s3 list_objects_v2 '{"Bucket":"novapay-backups-old","MaxKeys":5}'
call s3 list_buckets '{}'
```

**Evidência**
```
backup.sh:
2: cd /var/lib/novapay-payouts-db 2>/dev/null || exit 0
3: tar czf /var/backups/novapay/payouts-$(date +%F).tar.gz . && aws s3 cp ... s3://novapay-backups-old/ 2>/dev/null
cron: 0 2 * * * root /opt/novapay/backup.sh >/dev/null 2>&1

ls: cannot access '/var/lib/novapay-payouts-db': No such file or directory

/var/backups/novapay (o mais novo):
-rw-r--r--. 1 root root 2071 Nov  1 13:21 payouts-2026-11-01.tar.gz     (7 arquivos, 26/10 a 01/11, todos 2071 bytes)

s3 novapay-backups-<account-id>:  KeyCount 0
s3 novapay-backups-old:      NoSuchBucket: The specified bucket does not exist
s3 list_buckets (novapay):   novapay-backups-<account-id>, novapay-code-<account-id>-use2, novapay-receipts-<account-id>, novapay-web-<account-id>
```
`backup.sh` não tem linhas com palavras de segredo.

**O que significa para a NovaPay**
**O backup não funciona e ninguém percebe**:
- A pasta de origem `/var/lib/novapay-payouts-db` não existe, então o script sai com código 0 ("sucesso") sem fazer nada.
- Mesmo quando funcionava, enviava para `novapay-backups-old`, um bucket que não existe; o erro era jogado fora (`2>/dev/null`, `>/dev/null`).
- O bucket certo, `novapay-backups-<account-id>`, está vazio.
- A única cópia é local, no mesmo disco 93% cheio, e a mais nova é de **01/11/2026 (43 dias)**.
Se o servidor ou o disco se perderem, não há como recuperar os dados de repasses.
Não verificado: onde estão hoje os dados reais de repasses (a pasta de origem não existe; pode ter mudado de lugar).

**Recomendação (só texto)**
Descobrir onde estão os dados de repasses; corrigir origem e destino (`novapay-backups-<account-id>`); parar de esconder
erros; fazer o script falhar com código ≠ 0; alarme de "backup com mais de 1 dia"; testar uma restauração.
Aprovação: Priya Raman.

---

## Finding 5 - API alarms

**Comandos**
```
call lambda get_function_configuration '{"FunctionName":"novapay-api"}'   (variáveis de ambiente: só os nomes)
call logs filter_log_events  /aws/lambda/novapay-api, últimas 24h, padrões: "Task timed out", ERROR, Exception,
     "?timeout ?Timeout", "?error ?Error ?Traceback", REPORT   (paginado até o fim)
call cloudwatch get_metric_statistics AWS/Lambda FunctionName=novapay-api (Invocations, Errors, Throttles, Duration), 24h e 7 dias
call cloudwatch describe_alarms '{}'
```

**Evidência**
```
Runtime = python3.12   Handler = novapay_api.handler   arm64
Timeout = 15   MemorySize = 256   LastModified = 2026-12-11T19:17:36Z   State = Active
Env var NAMES: ACCOUNT_ID, AWS_S3_US_EAST_1_REGIONAL_ENDPOINT, BACKUPS_BUCKET, BUDGET_NAME, EVENT_BUS, LEGACY_TOKEN, RECEIPTS_BUCKET   (valores não copiados; LEGACY_TOKEN é segredo)

logs 24h: "Task timed out" 0 | ERROR 0 | Exception 0 | timeout 0 | error/Traceback 0
REPORT ... Duration: 3374.74 ms  Billed Duration: 3458 ms  Memory Size: 256 MB  Max Memory Used: 99 MB

métricas         24h      7 dias
Invocations      78       451
Errors           0        0
Throttles        0        0
Duration max     5580 ms  5836 ms
Duration média   3272 ms  2989 ms

describe_alarms: 8 alarmes, todos OK; NENHUM é do namespace AWS/Lambda / novapay-api:
  novapay-ledger|payments|payouts|refunds-throttles (DynamoDB), novapay-legacy-cpu-high, novapay-legacy-disk-high,
  novapay-legacy-idle-stop, novapay-legacy-status-check
  Só novapay-legacy-idle-stop tem ação (ec2:stop); os outros têm AlarmActions [].
```

**O que significa para a NovaPay**
A `novapay-api` está saudável agora (0 erros, 0 throttles, maior duração 5.8 s com limite de 15 s, memória
99/256 MB). Mas **não existe nenhum alarme para ela**, e nenhum alarme da NovaPay avisa ninguém (sem SNS). Se o
checkout quebrar ou começar a dar timeout, os clientes não conseguem pagar e o time só descobre quando alguém
reclamar.
Observação: duração média de ~3 s para uma API é alta; não investigado.

**Recomendação (só texto)**
Criar alarmes para `novapay-api`: Errors ≥ 1 em 5 min, Duration p99 perto do timeout (ex.: > 10 s), Throttles ≥ 1,
todos ligados a um tópico SNS com e-mail do on-call; ligar também os alarmes existentes ao SNS.
Aprovação: Priya Raman (custo de SNS/alarmes é pequeno; se recorrente, avisar Rachel Kim).

**Secret em texto puro:** a `novapay-api` guarda o `LEGACY_TOKEN` em texto puro nas variáveis de ambiente
(visível para quem tem `lambda:GetFunctionConfiguration`; valor não copiado). Recomendação: mover para o
Secrets Manager (ou SSM SecureString) e trocar o token.

---

## Status match

Fonte: `novapay status` (2026-12-15).

| Achado | Linha da status page | Explica? |
|---|---|---|
| Finding 1 - Disk (`payouts-debug.log` 5.5 GB, sem logrotate, cron de DEBUG) | `[amber] Legacy server  Disk 93% full` | Sim: `df -h` mostra 93% em `/` |
| Finding 2 - Timers (`novapay-payouts` + `payouts-old` às 18:00) | `[RED] Payouts  Bean & Bloom was paid twice on 7 evenings` | Sim, a causa; o log do servidor prova 4 noites, as outras 3 não verificadas |
| Finding 3 - Open doors (8081 e 22 abertas para 0.0.0.0/0, `permitrootlogin yes`, senha padrão no admin) | `[RED] Security  3 security problems` | Em parte: 8081 pública e SSH (22 aberta, root login); o 3º item é o da nota abaixo |
| Finding 4 - Backups (origem inexistente, bucket errado, erros escondidos) | `[RED] Data  Last payouts backup 43 days ago` | Sim: último tar local de 01/11/2026; bucket certo vazio |
| Finding 5 - API alarms (nenhum alarme para `novapay-api`, nenhum alarme com aviso) | `[amber] Checkout  Checkout works, but nobody is told if it breaks` | Sim: 0 erros agora, mas nenhum alarme AWS/Lambda |
| (sem achado) | `[green] Cost  $0.20 this month` | Nada a fazer |
| (sem achado) | `[grey] Agents  Your AWS agents arrive in Module 5` | Fora do escopo |

Nota: a terceira linha de Security (bucket de recibos público) não é coberta pela Trilha 1.
