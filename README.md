![Capa](imagens/capa.png)

# NovaPay · Infra & Ops Assessment com um time de agentes de IA

*AI-agent-driven infrastructure assessment of a payments platform on AWS: inventory, operational risks, incident runbook and remediation plan.*

> Conduzi o assessment de infraestrutura de uma fintech (fictícia) usando um time de agentes de IA no Claude Code: mapeamento somente leitura da AWS, runbook de resposta a incidentes e relatório de achados para a gestão, sempre com aprovação humana em cada passo.

![Arquitetura](imagens/arquitetura.png)

## Contexto

A **NovaPay** é uma fintech de pagamentos sem documentação de infraestrutura. A gestora de Infra & Ops precisava saber o que roda, o que está quebrado e quem deve aprovar cada correção. O ambiente tem dois lados:

- **Serverless:** API Lambda (`novapay-api`) atrás de API Gateway e CloudFront, tabelas DynamoDB, EventBridge e CloudWatch;
- **Legado:** um servidor EC2 de repasses (`novapay-payouts-legacy`), acessado só via **AWS Systems Manager**, sem SSH.

**Regra do projeto:** nada muda. Mapear, escrever e explicar. As correções ficam para uma fase posterior.

## Meu papel

**Infrastructure & Operations Engineer.** Dirigi dois agentes com papéis separados:

| Agente | Papel | Ferramentas |
|---|---|---|
| `infra-engineer` | Executa: inventário, runbook, relatório | Bash, Read, Write, Edit, Grep, Glob |
| `security-reviewer` | Revisa o trabalho do outro, **somente leitura** | Bash, Read, Grep, Glob |

Eu defini o escopo, revisei cada plano antes do "go", corrigi o que os agentes erraram e decidi o que entrava em cada documento.

## Resultados

| Achado | Evidência | Impacto |
|---|---|---|
| **Repasses em dobro** | Dois crons (`novapay-payouts` e `payouts-old`) rodam o mesmo script às 18:00 | **US$ 1.793** pagos em dobro em 7 noites; o log do servidor prova 4 delas |
| **Portas abertas** | SSH (22) e admin (8081) abertos para `0.0.0.0/0`; `PermitRootLogin yes` | Superfície de ataque exposta à internet |
| **Disco** | `df -h` em **93%**; log de debug de 5,5 GB sem rotação | Repasses podem falhar quando o disco encher |
| **Backups** | Script aponta para uma pasta e um bucket que não existem e esconde os erros; cópia local mais nova com **43 dias**; bucket certo vazio | Não há backup confiável dos repasses |
| **API sem alarme** | `novapay-api` sem nenhum alarme ligado a aviso | Checkout pode cair sem ninguém saber |
| **Recibos públicos** | Apontado pela página de status (fora do escopo desta trilha, não verificado) | Recibos de clientes podem ser lidos por estranhos |

**Na AWS, só uma ação mudou estado:** ligar o servidor legado para inspecioná-lo. Todo o resto foi leitura, provado ao final pelo próprio agente.

## Entregáveis

| Arquivo | Conteúdo |
|---|---|
| [`ops/INVENTORY.md`](ops/INVENTORY.md) | Mapa somente leitura: comando, saída que prova (sem segredos) e significado de cada achado, mais a tabela de correspondência com a página de status |
| [`ops/RUNBOOK.md`](ops/RUNBOOK.md) | Uma ficha por achado: Sintoma, Confirmar, Correção segura (cada passo com como desfazer), Conferir e Chamar (aprovador conforme a política) |
| [`ops/FINDINGS.md`](ops/FINDINGS.md) | Uma página para a gestora: achados em ordem de risco, em linguagem simples, com impacto em dinheiro e clientes |

## Evidências

Prints do trabalho real, com número de conta, IDs de recursos, endereço da plataforma e caminho do workspace removidos.

| O que mostra | Print |
|---|---|
| O plano do agente e a minha aprovação, antes de qualquer ação | ![Plano do agente e o go](imagens/01-plan-and-go.png) |
| Os agentes em `.claude/agents/` no repositório de trabalho | ![Agentes no repositório](imagens/02-agents-and-claude-md.png) |
| Os comandos somente leitura no servidor legado pelo SSM (disco em 93%) | ![Comandos SSM](imagens/03-ssm-commands.png) |
| Um cartão do runbook: repasses em dobro, com como desfazer cada passo e quem aprova | ![Cartão do runbook](imagens/05-runbook-card.png) |
| Os achados ao lado da página de status da plataforma | ![Achados e status](imagens/06-findings-and-status.png) |

## Como trabalhei

- **Somente leitura até o OK humano.** Cada pedido começava com "planeje primeiro e espere o meu OK". O inventário rodou em *plan mode*, que trava o agente até a aprovação do plano.
- **Só SSM, nunca SSH.** Os comandos no servidor foram enviados por SSM Run Command, com uma lista fixa de chamadas de leitura.
- **Segredos nunca exibidos.** O token do GitHub foi lido do ambiente por um script temporário, apagado logo depois, e nunca apareceu em tela, URL ou commit.
- **Revisão cruzada.** O `security-reviewer` revisou o runbook (8 riscos) e o relatório final, sem alterar arquivos.
- **Histórico auditável.** 9 commits, todos com coautoria humano + agente.

## O que a supervisão humana pegou

- **Aprovador errado:** o agente omitiu a gerente de Payments ao montar o "quem chamar". Um `grep` na política mostrou que qualquer mudança que mexe em dinheiro passa por ela, e o runbook foi corrigido antes de ser escrito.
- **Ponto que a revisão não cobriu:** o login por senha no SSH. Hoje ele já está desligado, mas a ficha passou a fixar `PasswordAuthentication no` explicitamente, para que nenhuma mudança futura o religue.
- **Afirmações sem prova:** a revisão final encontrou frases mais fortes que as evidências ("permite entrar direto como root", "não há como recuperar os dados"). Elas foram reescritas para dizer só o que o inventário prova.
- **Transparência do agente:** o próprio agente relatou que um valor sensível ficou por um tempo num arquivo temporário e que ele o apagou. O achado de fundo, um token em texto puro na configuração da função, entrou no relatório.

## Stack

AWS (EC2, Systems Manager, Lambda, API Gateway, DynamoDB, S3, CloudFront, CloudWatch, EventBridge, IAM) · Claude Code com subagentes · Git/GitHub (token fine-grained, escopo de 1 repositório) · Python/boto3

## Próximos passos

Executar as fichas do runbook com as aprovações definidas na política (servidor, segurança, dinheiro e custo) e automatizar o on-call com agentes rodando na própria AWS.

---

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp).

**Portfólio completo:** [Cloud, DevOps e Agentes de IA](https://medium.com/@xyko/portf%C3%B3lio-cloud-devops-e-agentes-de-ia-5ae8948780c5) — todos os projetos, com artigos e repositórios.

**Francisco Corrêa (Xyko)** · [LinkedIn](https://www.linkedin.com/in/francisco-corr%C3%AAa) · [Medium](https://medium.com/@xyko) · [GitHub](https://github.com/xykodevops)
