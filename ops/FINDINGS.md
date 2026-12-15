> Versão sanitizada para portfólio: IDs de instância e security group, IP público e conta AWS substituídos por placeholders. Ambiente de laboratório de uma empresa fictícia.

# Achados NovaPay - 15/12/2026

O servidor antigo de repasses (`novapay-payouts-legacy`) tem problemas sérios: portas abertas para a internet, repasses pagos em dobro, disco quase cheio e backups que não funcionam; a API não tem alarme e o bucket de recibos aparece como público na página de status.
Nada foi corrigido ainda. Cada item aponta a ficha do `ops/RUNBOOK.md` com o plano e quem precisa aprovar; as provas estão em `ops/INVENTORY.md`.

## 1. Portas abertas
- O que acontece: a página de admin antiga (`http://<public-ip>:8081`) está aberta para a internet e responde `401` pedindo uma senha (Basic Auth, sem HTTPS). A porta de acesso remoto (SSH, 22) também está aberta para todos e aceita login de root (`PermitRootLogin yes`), mas o login por senha está desligado: é preciso ter a chave SSH. O token `LEGACY_TOKEN` está em texto puro nas configurações da `novapay-api`.
- Dinheiro e clientes: o código lido sugere uma senha padrão fixa e um formulário para trocar a conta bancária de repasse; isso é possível, não verificado na página. Se for verdade, alguém de fora poderia desviar o dinheiro dos merchants.
- Página de status: `[RED] Security  3 security problems`
- Ficha: `Ficha 3 - Portas abertas` do `ops/RUNBOOK.md`
- Chamar: Sam Okafor e Priya Raman; Mei Chen na troca do `LEGACY_TOKEN` (mexe nos repasses).

## 2. Repasses em dobro
- O que acontece: duas tarefas agendadas iguais rodam o mesmo programa de repasses às 18:00, e a API aceita as duas.
- Dinheiro e clientes: a Bean & Bloom recebe o repasse duas vezes por noite. US$ 1.793 em 7 noites, segundo a página de status; o log do servidor prova 4 dessas noites (11 a 14/12).
- Página de status: `[RED] Payouts  Bean & Bloom was paid twice on 7 evenings`
- Ficha: `Ficha 2 - Repasses em dobro` do `ops/RUNBOOK.md`
- Chamar: Mei Chen e Priya Raman para desligar o cron duplicado (mexe em repasses); conferir/corrigir os pagamentos já duplicados (inclusive consultar o ledger DynamoDB `novapay-ledger` e a tabela de repasses `novapay-payouts`) é só com Mei Chen.

## 3. Disco
- O que acontece: o disco de 8 GB está 93% cheio; a maior parte é um único arquivo de log (5,5 GB) que cresce enquanto o servidor está ligado, com mensagens inúteis, e nunca é limpo. O alarme de disco só dispara em 97% e não avisa ninguém.
- Dinheiro e clientes: quando o disco encher, o repasse das 18:00 pode falhar e os merchants podem não ser pagos.
- Página de status: `[amber] Legacy server  Disk 93% full`
- Ficha: `Ficha 1 - Disco` do `ops/RUNBOOK.md`
- Chamar: Priya Raman (servidor legado, alarmes, logs).

## 4. Backups
- O que acontece: o backup noturno não copia nada e ainda assim diz "sucesso": a pasta de origem não existe, o destino aponta para um bucket que não existe e os erros são escondidos. O bucket certo está vazio. A cópia mais nova é de 01/11/2026, 43 dias (contados em 14/12), e fica no mesmo disco quase cheio.
- Dinheiro e clientes: se o servidor ou o disco se perderem, não há backup confiável dos dados de repasses.
- Página de status: `[RED] Data  Last payouts backup 43 days ago`
- Ficha: `Ficha 4 - Backups` do `ops/RUNBOOK.md`
- Chamar: Priya Raman, com Sam Okafor (bucket de backup privado e acessos) e Rachel Kim (custo mensal do armazenamento); Mei Chen avisada.

## 5. Alarme da API
- O que acontece: a `novapay-api` está saudável hoje (0 erros em 7 dias), mas não existe nenhum alarme para ela, e nenhum alarme da NovaPay avisa uma pessoa.
- Dinheiro e clientes: se o checkout quebrar, os clientes não conseguem pagar e o time só descobre quando alguém reclamar.
- Página de status: `[amber] Checkout  Checkout works, but nobody is told if it breaks`
- Ficha: `Ficha 5 - Alarme da API` do `ops/RUNBOOK.md`
- Chamar: Priya Raman; Rachel Kim se o custo de SNS/alarmes for recorrente.

## 6. Bucket de recibos público
- O que acontece: segundo a página de status, o bucket de recibos é público: qualquer pessoa com um link pode ler o recibo de um cliente. Nada mais foi verificado sobre ele (ficou fora da Trilha 1).
- Dinheiro e clientes: recibos de clientes podem ser lidos por estranhos.
- Página de status: `[RED] Security  3 security problems` (3º item: `The receipts bucket is public: anyone with a link can read a customer's receipt`)
- Ficha: nenhuma ainda
- Chamar: Sam Okafor

## Perguntas em aberto
- Onde estão hoje os dados de repasses? A pasta que o backup copia não existe (Ficha 4).
- Qual será o nome do tópico SNS e o e-mail do on-call que recebe os avisos (Ficha 5)?
- Como as tarefas das 18:00 (repasses) e das 02:00 (backup) rodam, se o servidor fica desligado na maior parte do tempo?
- As outras 3 noites de repasse em dobro não aparecem no log do servidor; precisam ser conferidas no ledger da API.
- Região: o `POLICY.md` diz `us-east-1`, mas a stack da NovaPay está em `us-east-2`. Qual vale?
