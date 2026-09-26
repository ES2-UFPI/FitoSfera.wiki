# Visão Geral

## Organização top-down

O FitoSfera será dividido em quatro camadas concêntricas.

```mermaid
flowchart TD
    subgraph AP["apresentação — React Native / Expo Router"]
        direction TB
        AP1["telas"]
        AP2["componentes"]
        AP3["contextos"]
    end

    subgraph AL["aplicação — orquestração"]
        direction TB
        AL1["casos de uso"]
        AL2["serviços de aplicação"]
    end

    subgraph DM["domínio — regras de negócio, sem dependência externa"]
        direction TB
        DM1["modelos"]
        DM2["regras"]
        DM3["serviços de domínio"]
        DM4["portas (interfaces)"]
    end

    subgraph IN["infraestrutura — implementa as portas"]
        direction TB
        IN1["sensores"]
        IN2["persistência"]
        IN3["catálogo"]
        IN4["notificações"]
    end

    CP(["composição — único módulo que vai instanciar<br/>classes concretas e montar o container"])

    AP -->|usa| AL
    AL -->|usa| DM
    IN -.->|implementa portas de| DM
    CP -->|monta e injeta| AP
    CP -->|monta e injeta| AL
    CP -->|monta e injeta| IN
```

## Divisão em módulos/sub-sistemas

Estrutura de pastas planejada para o início da implementação:

| Módulo | Pastas previstas | Responsabilidade |
|---|---|---|
| **Domínio** | `src/dominio/{modelos,regras,servicos,portas}` | Entidades, regras de cuidado da planta e os contratos (portas) que o resto do sistema deverá respeitar. Não pode depender de nenhuma outra camada. |
| **Aplicação** | `src/aplicacao/{casos-de-uso,servicos}` | Uma classe por ação do usuário (ex.: `RegistrarRega`, `AdicionarPlantaAoJardim`); vai orquestrar o domínio, sem decidir regra de negócio. |
| **Infraestrutura** | `src/infraestrutura/{sensores,persistencia,catalogo,notificacoes,tempo}` | Implementações concretas das portas: HTTP/simulação de sensor, AsyncStorage, catálogo local em JSON, notificações Expo. |
| **Apresentação** | `src/apresentacao/{telas,componentes,contextos,tema}` + `app/` | Interface React Native. `app/` (rotas do Expo Router) deverá só delegar para as telas em `apresentacao/`. |
| **Composição** | `src/composicao/` | Raiz de composição: único ponto do projeto que vai instanciar classes concretas de infraestrutura e injetá-las nos casos de uso. |

## Regras de comunicação entre módulos

- **Apresentação → Aplicação → Domínio.** A interface deve chamar casos de uso e os casos de uso
  chamam o domínio. 
- **Domínio nunca dependerá de Infraestrutura.** A comunicação vai acontecer por inversão: o
  domínio declara **portas** (`LeitorDeSensor`, `RepositorioDePlantas`, `Relogio`, etc.) e a
  infraestrutura as implementa. Não há necessidade de informar quem consome uma porta acerca da classe concreta por
  trás da mesma.
- **Composição será o único módulo a conhecer os dois lados.** O arquivo compositor deve ser o único do projeto a importar tanto classes de
  domínio/aplicação quanto classes concretas de infraestrutura, fazendo a ligação por injeção de
  dependência via construtor. Assim, trocar uma implementação se resolve inteiramente dentro desse arquivo.
- **Interfaces segregadas por quem consome.** `LeitorDeSensor` (uma leitura pontual) e
  `MonitorDeSensor` (assinatura contínua) serão portas separadas mesmo quando o mesmo adaptador
  implementar as duas, para que cada consumidor dependa só do que usa.

## Bibliotecas e módulos de terceiros

Bibliotecas de terceiros só deverão aparecer nas camadas externas (**infraestrutura** e
**apresentação**); nenhuma delas pode ser importada pelo domínio ou pela aplicação.

| Biblioteca | Onde será usada | Papel |
|---|---|---|
| `expo` / `react-native` | apresentação | runtime do app e dos componentes de UI |
| `expo-router` | apresentação (`app/`) | roteamento por arquivo |
| `@react-native-async-storage/async-storage` | infraestrutura (`persistencia/`) | persistência local, por trás dos repositórios |
| `expo-notifications` | infraestrutura (`notificacoes/`) | agendamento dos lembretes |
| `expo-background-task` + `expo-task-manager` | infraestrutura (`notificacoes/`) | reavaliação periódica do jardim em segundo plano |
| `react-native-svg` | apresentação | desenho vetorial (logo, anéis de estado) |
| `jest` + `ts-jest` | testes | testes de unidade planejados para o domínio, sem emulador |

## Comunicação com outros sistemas

O FitoSfera **não terá back-end próprio**. A única comunicação externa prevista é com o
dispositivo sensor (hardware baseado em ESP32, ver [Diagrama de Implantação](Diagrama-de-Implantacao)),
via HTTP na rede local ou tecnologias de proximidade como BLE. Não está
prevista nuvem, API externa nem autenticação.

## Padrão arquitetural escolhido e como será adaptado

**Padrão escolhido:** arquitetura hexagonal (*ports and adapters*, Alistair Cockburn), combinada
com a separação em camadas do Clean Architecture (Robert C. Martin) para dar nomes explícitos ao
que, no hexágono original, é só "dentro" e "fora".

**Como será adaptado:**

1. Em vez do hexágono único de Cockburn, o projeto vai nomear quatro camadas lineares (domínio →
   aplicação → infraestrutura → apresentação), o que é mais fácil de mapear direto para pastas em
   um projeto Expo/React Native.
2. As portas do domínio (`src/dominio/portas/`) vão fazer o papel das interfaces primárias e
   secundárias do hexágono: `LeitorDeSensor`/`MonitorDeSensor` serão portas *secundárias* (o
   domínio pede dados a fora), enquanto os casos de uso em `aplicacao/casos-de-uso/` farão o
   papel de portas *primárias* (a interface pede ações ao domínio).
3. Será acrescentada uma quinta camada que o hexágono clássico não nomeia: a **raiz de
   composição** (`src/composicao/`). Ela é necessária porque React Native não tem um contêiner de
   DI pronto, fazendo-se necessário que alguém monte as implementações concretas e ligue-as às portas antes de a
   interface subir, e o plano é concentrar essa montagem em um único lugar (`criarContainer.ts`)
   em vez de espalhar `new` pelas telas.
4. Uma `FabricaDeSensor` vai generalizar o lado dos adaptadores secundários: como o hardware do
   sensor ainda está em desenvolvimento pela equipe de hardware, a proposta é registrar múltiplos
   adaptadores (simulado e HTTP) atrás da mesma porta, permitindo que a equipe de software
   trabalhe o app inteiro sem que o hardware atrase o desenvolvimento.