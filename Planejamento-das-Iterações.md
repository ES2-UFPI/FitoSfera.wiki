## Histórico do documento

| Data       | Descrição                                                    | Autor                           |
| ---------- | ------------------------------------------------------------ | ------------------------------- |
| 13/10/2026 | Criação do planejamento da Sprint I                          | Lucas Vilarinho, Matheus Aguiar |
| 15/10/2026 | Alinhamento com o Project (histórias de usuário, tasks, prioridades e backlog da Sprint II) | Lucas Vilarinho |
| 17/10/2026 | Reestruturação da página conforme novas Issues | Lucas Vilarinho |

## Como o planejamento é acompanhado

O planejamento está no Project [FitoSfera - Product Backlog](https://github.com/orgs/ES2-UFPI/projects/119), e esta página resume o seu estado.

| View | O que mostra |
| ---- | ------------ | 
| **Backlog** | Histórias de usuário e a BASE, por status (Backlog, Sprint Backlog, Done), com prioridade e sprint 
| **Sprint Development** | Tasks da sprint atual, por status (Sprint Backlog, In Progress, In Review, Done) 
| **Table** | Todos os itens em lista 

Convenções:
- Cada história (USxx) e a BASE são issues com sub-issues; cada sub-issue é uma task com o prefixo da história no título, por exemplo `[US05]`.
- Uma história só é finalizada quando todas as suas tasks estão em Done.

# Sprint - 1a Iteração

## Informações da Sprint

| Descrição                  | Valor              |
| -------------------------- | ------------------ |
| Data de início             | 15/10/2026         |
| Data de término            | 27/10/2026         |
| Duração (prevista)         | 12 dias            |
| Líder da Sprint            | Matheus Aguiar     |
| Itens na Sprint            | 8 (7 histórias e a BASE) |
| Tasks na Sprint            | 36                 |
| Total de pontos planejados | 112 pontos         |

## Papéis

| Papel                          | Nome            |
| ------------------------------ | --------------- |
| Product Owner                  | Lucas Vilarinho |
| Scrum Master / Líder da Sprint | Matheus Aguiar  |
| Desenvolvedor                  | Felipe Gabriel  |
| Desenvolvedor                  | Gabriel Araújo  |
| Desenvolvedor                  | Lucas Vilarinho |
| Desenvolvedor                  | Matheus Aguiar  |

## Planejamento da Sprint I

| Item | Prioridade | Tasks | Pontos | Responsável(is) | Finalizada? |
| ---- | ---------- | ----- | ------ | --------------- | ----------- |
| [BASE](https://github.com/ES2-UFPI/FitoSfera/issues/62) | Urgent | [#42](https://github.com/ES2-UFPI/FitoSfera/issues/42) Definir o padrão de branches, commits e pull requests; [#43](https://github.com/ES2-UFPI/FitoSfera/issues/43) Configurar CI com verificação de tipos a cada pull request; [#44](https://github.com/ES2-UFPI/FitoSfera/issues/44) Definir a Definition of Done do time; [#51](https://github.com/ES2-UFPI/FitoSfera/issues/51) Criar o catálogo de espécies e definir o seu schema; [#52](https://github.com/ES2-UFPI/FitoSfera/issues/52) Definir o formato do armazenamento local e a versão de schema | 16 | Lucas Vilarinho | ✅ |
| [US01 — Cadastro de planta pela busca por nome](https://github.com/ES2-UFPI/FitoSfera/issues/1) | High | [#21](https://github.com/ES2-UFPI/FitoSfera/issues/21) Criar a busca de espécies por nome com autocomplete; [#22](https://github.com/ES2-UFPI/FitoSfera/issues/22) Adicionar a planta selecionada ao jardim virtual; [#23](https://github.com/ES2-UFPI/FitoSfera/issues/23) Associar os valores recomendados da espécie à planta cadastrada; [#24](https://github.com/ES2-UFPI/FitoSfera/issues/24) Exibir mensagem de confirmação após o cadastro | 14 | Lucas Vilarinho (#22, #23); Felipe Gabriel (#21); Matheus Aguiar (#24) | ⏳ |
| [US03 — Painel com os dados do sensor](https://github.com/ES2-UFPI/FitoSfera/issues/3) | High | [#33](https://github.com/ES2-UFPI/FitoSfera/issues/33) Criar o painel com umidade, temperatura e luz em tempo quase real; [#34](https://github.com/ES2-UFPI/FitoSfera/issues/34) Comparar o valor atual com o recomendado da espécie; [#35](https://github.com/ES2-UFPI/FitoSfera/issues/35) Destacar visualmente os valores fora do ideal; [#36](https://github.com/ES2-UFPI/FitoSfera/issues/36) Exibir o horário da última leitura | 10 | Felipe Gabriel (#33, #34, #36); Gabriel Araújo (#35) | ⏳ |
| [US04 — Notificações para aguar ou reposicionar a planta](https://github.com/ES2-UFPI/FitoSfera/issues/4) | High | [#25](https://github.com/ES2-UFPI/FitoSfera/issues/25) Enviar notificação push quando a leitura sair da faixa ideal; [#26](https://github.com/ES2-UFPI/FitoSfera/issues/26) Montar o texto da notificação com a planta e a ação necessária; [#27](https://github.com/ES2-UFPI/FitoSfera/issues/27) Abrir o detalhamento da planta ao tocar na notificação; [#28](https://github.com/ES2-UFPI/FitoSfera/issues/28) Respeitar o horário configurado ao enviar lembretes | 18 | Matheus Aguiar | ⏳ |
| [US05 — Jardim virtual com todas as plantas](https://github.com/ES2-UFPI/FitoSfera/issues/5) | High | [#17](https://github.com/ES2-UFPI/FitoSfera/issues/17) Criar a tela do jardim virtual em lista ou grade; [#18](https://github.com/ES2-UFPI/FitoSfera/issues/18) Exibir nome, foto e status resumido de cada planta na lista; [#19](https://github.com/ES2-UFPI/FitoSfera/issues/19) Criar o estado vazio com convite para cadastrar a primeira planta; [#20](https://github.com/ES2-UFPI/FitoSfera/issues/20) Abrir o detalhamento ao tocar em uma planta | 11 | Lucas Vilarinho | ✅ |
| [US08 — Registro da última rega](https://github.com/ES2-UFPI/FitoSfera/issues/8) | High | [#53](https://github.com/ES2-UFPI/FitoSfera/issues/53) Definir a porta de regas e a política de retenção do histórico; [#29](https://github.com/ES2-UFPI/FitoSfera/issues/29) Criar o botão "Registrar rega" na tela da planta; [#30](https://github.com/ES2-UFPI/FitoSfera/issues/30) Criar a tela de histórico das últimas regas; [#31](https://github.com/ES2-UFPI/FitoSfera/issues/31) Usar a última rega no cálculo do próximo lembrete; [#32](https://github.com/ES2-UFPI/FitoSfera/issues/32) Exibir data e hora da última rega | 11 | Lucas Vilarinho (#53); Felipe Gabriel (#29); Matheus Aguiar (#30, #31, #32) | ⏳ |
| [US02 — Conexão do app com o sensor](https://github.com/ES2-UFPI/FitoSfera/issues/2) | Medium | [#45](https://github.com/ES2-UFPI/FitoSfera/issues/45) Definir a porta de leitura de sensor no domínio; [#46](https://github.com/ES2-UFPI/FitoSfera/issues/46) Criar o adaptador simulado de sensor para desenvolvimento sem hardware; [#47](https://github.com/ES2-UFPI/FitoSfera/issues/47) Criar o fluxo de pareamento do app com o sensor via BLE; [#48](https://github.com/ES2-UFPI/FitoSfera/issues/48) Exibir o status da conexão do sensor no app; [#49](https://github.com/ES2-UFPI/FitoSfera/issues/49) Associar um sensor pareado a uma planta do jardim; [#50](https://github.com/ES2-UFPI/FitoSfera/issues/50) Tratar falhas de pareamento e perda de conexão com mensagem clara | 21 | Lucas Vilarinho (#45); Felipe Gabriel (#46, #49); Gabriel Araújo (#47, #48, #50) | ⏳ |
| [US06 — Detalhamento da planta](https://github.com/ES2-UFPI/FitoSfera/issues/6) | Medium | [#58](https://github.com/ES2-UFPI/FitoSfera/issues/58) Exibir valores atuais do sensor ao lado dos recomendados; [#59](https://github.com/ES2-UFPI/FitoSfera/issues/59) Mostrar data de cadastro, última rega e histórico; [#60](https://github.com/ES2-UFPI/FitoSfera/issues/60) Concentrar as ações no detalhe (registrar rega, editar, excluir); [#61](https://github.com/ES2-UFPI/FitoSfera/issues/61) Organizar o detalhamento em uma única tela legível | 11 | Gabriel Araújo | ⏳ |