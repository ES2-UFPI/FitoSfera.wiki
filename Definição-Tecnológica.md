# Definição Tecnológica

Tecnologias já escolhidas antes do início do código, para orientar a primeira sprint:

| Camada | Tecnologia escolhida | Motivação |
|---|---|---|
| Aplicativo | Expo SDK 57 + React Native 0.86 | Ciclo de desenvolvimento curto e distribuição imediata via Expo Go, sem exigir build nativo a cada mudança. |
| Linguagem | TypeScript (modo estrito) | Todo o domínio poderá ser checado em tempo de compilação; os contratos de porta se tornam interfaces verificadas pelo compilador. |
| Navegação | Expo Router | Rotas por arquivo (`app/`); os arquivos de rota devem ficar finos, só delegando para as telas em `apresentacao/`. |
| Persistência | `@react-native-async-storage/async-storage` | Armazenamento local no próprio aparelho; o app não vai exigir cadastro, login nem conexão com servidor. |
| Notificações | `expo-notifications` | Lembretes de rega e de reposicionamento da planta. |
| Tarefa periódica | `expo-background-task` + `expo-task-manager` | Reavaliação do jardim a cada 30 minutos (provisório), mesmo com o app em segundo plano. |
| Desenho/UI | `react-native-svg` | Ícones e indicadores (anel de severidade, logo) recriados em vetor, sem depender de imagens. |
| Testes | Jest + ts-jest | O domínio será TypeScript puro, então poderá ser testado sem emulador Android. |
| Banco de dados | Nenhum SGBD — armazenamento chave-valor local (AsyncStorage) + catálogo estático em JSON | Escopo de uso é um jardim doméstico; não há necessidade prevista de consultas complexas nem de um SGBD relacional. |
| Comunicação externa | HTTP/BLE/JSON com o sensor (`AdaptadorSensorHttp`), na rede local | Único ponto de integração planejado do app com um sistema externo (o firmware do sensor); ver [Diagrama de Implantação](Diagrama-de-Implantacao). |
| Plataforma-alvo | Android apenas (`platforms: ["android"]` no `app.json`) | Escopo deliberado do projeto: um app para quintal/varanda, não multiplataforma. |

## Por que não haverá back-end

O app está sendo desenhado para funcionar sem servidor: todo o estado (jardim, preferências)
ficará no aparelho, e a única fonte de dados externa será o sensor ambiental, consultado
diretamente pela rede local. Essa escolha simplifica a implantação (sem custo de hospedagem, sem
autenticação) e é compatível com o escopo do projeto.