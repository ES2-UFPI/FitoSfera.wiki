# Detalhamento dos Módulos

## `dominio/` (planejado)

| Sub-módulo | Funcionalidade prevista |
|---|---|
| `modelos/` | Entidades e value objects: `Planta`, `EspecieVegetal`, `FaixaIdeal`, `LeituraAmbiental`, `Diagnostico`, `EstadoDePlanta`, `Severidade`, `CicloFrutificacao`, `Lembrete`, `PreferenciasDoUsuario`. |
| `regras/` | As verificações de cuidado (`RegraDeCuidado` e quatro implementações) e o `AvaliadorDeCuidados`, que vai executá-las. |
| `servicos/` | `PoliticaDeLembrete` (quando notificar) e `MontadorDeMensagem` (o texto da notificação). |
| `portas/` | Interfaces que a infraestrutura vai implementar: `LeitorDeSensor`, `MonitorDeSensor`, `RepositorioDePlantas`, `RepositorioDeCatalogo`, `RepositorioDePreferencias`, `AgendadorDeLembretes`, `Relogio`, `GeradorDeIdentificador`. |

## `aplicacao/` (planejado)

| Sub-módulo | Funcionalidade prevista |
|---|---|
| `casos-de-uso/` | Uma classe por ação do usuário — `AdicionarPlantaAoJardim`, `RemoverPlantaDoJardim`, `RegistrarRega`, `ListarJardimVirtual`, `ObterDetalhesDaPlanta`, `ObterLeituraAmbiental`, `PesquisarEspecies`, `AjustarPreferencias`, `ExecutarVerificacaoPeriodica`. Cada uma deverá receber as portas de que precisa pelo construtor. |
| `servicos/` | `AvaliadorDoJardim`, que vai cruzar plantas salvas, catálogo de espécies e leitura do sensor para produzir um `ResumoDePlanta` avaliado. |

## `infraestrutura/` (planejado)

| Sub-módulo | Funcionalidade prevista |
|---|---|
| `sensores/` | `AdaptadorSensorSimulado` (gera valores plausíveis para desenvolver sem hardware), `AdaptadorSensorHttp` (vai consultar o dispositivo real por HTTP/BLE), `FabricaDeSensor` (escolhe qual dos dois usar), `MapeadorDeRespostaDoSensor` (traduz o JSON do dispositivo para `LeituraAmbiental`). |
| `persistencia/` | `RepositorioDePlantasAsyncStorage` e `RepositorioDePreferenciasAsyncStorage`, cada um com seu mapeador (`MapeadorDePlanta`), gravando no armazenamento do aparelho. |
| `catalogo/` | `RepositorioDeCatalogoLocal`, que vai ler um `catalogo-plantas.json` (a meta inicial é reunir umas 28 espécies comuns) e usar `NormalizadorDeTexto` para busca sem acento/maiúscula. |
| `notificacoes/` | `AgendadorDeLembretesExpo` / `AgendadorDeLembretesInativo` (carregado sob demanda, já que `expo-notifications` derruba o Expo Go se importado estaticamente) e `VerificadorPeriodico`, que vai registrar a tarefa de 3 em 3 horas. |
| `tempo/` | `RelogioDoSistema` (implementa a porta `Relogio`) e `GeradorDeIdentificadorAleatorio`. |

## `apresentacao/` (planejado)

| Sub-módulo | Funcionalidade prevista |
|---|---|
| `telas/` | Uma tela por rota: jardim virtual, ambiente (leitura ao vivo do sensor), adicionar planta, ajustes, modais de detalhe/nova planta. |
| `componentes/` | Peças reutilizáveis: `CartaoDePlanta`, `AnelDeEstado` (severidade em cor), `MedidorAmbiental`, `LinhaDoTempoDeFrutificacao`, `BarraDeComparacao`, etc. |
| `contextos/` | `ProvedorDoAplicativo`/`ContextoDoAplicativo`, que vai expor o container de casos de uso para as telas via `useAmbiente`. |
| `tema/` | Paleta de cores e estilos compartilhados. |

## `composicao/` (planejado)

`criarContainer.ts` deverá ser o único arquivo do projeto que importa classes concretas de
infraestrutura. Vai instanciar repositórios, adaptador de sensor, regras de cuidado e casos de
uso, devolvendo um `Container` (interface).

---

## Diagrama de classes planejado — avaliação de cuidados (Strategy)

```mermaid
classDiagram
    class RegraDeCuidado {
        <<interface>>
        +identificador: string
        +avaliar(contexto) Diagnostico
    }
    class RegraDeFaixaAmbiental {
        <<abstract>>
        #categoria() CategoriaDeCuidado
        #faixaIdeal(especie) FaixaIdeal
        #valorMedido(leitura) number
        +avaliar(contexto) Diagnostico
    }
    class RegraUmidadeAmbiente
    class RegraTemperatura
    class RegraLuminosidade
    class RegraIntervaloDeRega

    class AvaliadorDeCuidados {
        -regras: RegraDeCuidado[]
        +avaliar(contexto) EstadoDePlanta
        +comRegraAdicional(regra) AvaliadorDeCuidados
    }
    class EstadoDePlanta {
        +diagnosticos: Diagnostico[]
        +severidade() Severidade
        +resumo() string
    }
    class Diagnostico {
        +categoria: CategoriaDeCuidado
        +severidade: Severidade
        +mensagemSimples: string
    }

    RegraDeCuidado <|.. RegraDeFaixaAmbiental
    RegraDeCuidado <|.. RegraIntervaloDeRega
    RegraDeFaixaAmbiental <|-- RegraUmidadeAmbiente
    RegraDeFaixaAmbiental <|-- RegraTemperatura
    RegraDeFaixaAmbiental <|-- RegraLuminosidade
    AvaliadorDeCuidados o-- "many" RegraDeCuidado
    AvaliadorDeCuidados --> EstadoDePlanta : produz
    EstadoDePlanta o-- "many" Diagnostico
```

## Diagrama de classes planejado — fonte de dados do sensor (Factory + Adapter)

```mermaid
classDiagram
    class LeitorDeSensor {
        <<interface>>
        +lerAtual(idSensor) LeituraAmbiental
    }
    class MonitorDeSensor {
        <<interface>>
        +assinar(idSensor, aoReceber, aoFalhar) CancelarAssinatura
    }
    class AdaptadorSensorSimulado
    class AdaptadorSensorHttp {
        -enderecoBase: string
        -mapeador: MapeadorDeRespostaDoSensor
    }
    class FabricaDeSensor {
        -fontes: Map
        +registrar(fonte) FabricaDeSensor
        +montar(preferencias) SensorMontado
    }

    LeitorDeSensor <|.. AdaptadorSensorSimulado
    MonitorDeSensor <|.. AdaptadorSensorSimulado
    LeitorDeSensor <|.. AdaptadorSensorHttp
    MonitorDeSensor <|.. AdaptadorSensorHttp
    FabricaDeSensor ..> AdaptadorSensorSimulado : cria
    FabricaDeSensor ..> AdaptadorSensorHttp : cria
```

## Diagrama de sequência planejado — de uma leitura do sensor ao cartão na tela

```mermaid
sequenceDiagram
    participant UI as TelaJardimVirtual
    participant CU as ListarJardimVirtual
    participant AJ as AvaliadorDoJardim
    participant LS as LeitorDeSensor
    participant AC as AvaliadorDeCuidados
    participant R as RegraDeCuidado
    participant EP as EstadoDePlanta

    UI->>CU: executar()
    CU->>AJ: avaliarTodas()
    AJ->>LS: lerAtual(idSensor)
    LS-->>AJ: LeituraAmbiental
    AJ->>AC: avaliar(contexto)
    loop cada regra registrada
        AC->>R: avaliar(contexto)
        R-->>AC: Diagnostico | null
    end
    AC-->>AJ: EstadoDePlanta
    AJ-->>CU: ResumoDePlanta[]
    CU-->>UI: dados para CartaoDePlanta
    Note over EP: EstadoDePlanta também vai alimentar<br/>PoliticaDeLembrete, para decidir a notificação
```

---

## Padrões de projeto planejados

O plano é usar pelo menos os padrões de projeto abaixo. Os dois primeiros são detalhados por
resolverem os pontos mais críticos da arquitetura (extensibilidade das regras de cuidado e
substituição do transporte de sensor).

### 1. Strategy — `RegraDeCuidado`

**Problema:** o app precisa avaliar uma planta sob vários critérios independentes (umidade,
temperatura, luminosidade, intervalo de rega), e essa lista deve poder crescer sem alterar quem
já estiver pronto.

**Solução planejada:** cada critério será uma implementação de `RegraDeCuidado`, e
`AvaliadorDeCuidados` deve apenas percorrer a lista recebida no construtor, sem conhecer nenhuma
regra concreta. 

### 2. Factory — `FabricaDeSensor`

**Problema:** o hardware do sensor real ainda está em desenvolvimento pela equipe de hardware; o
app precisa rodar por inteiro com dados simulados enquanto isso e trocar para o dispositivo real
posteriormente.

**Solução planejada:** `FabricaDeSensor` vai manter um registro de fontes (`FonteRegistrada`) e
montar o par `LeitorDeSensor`/`MonitorDeSensor` correto a partir da preferência do usuário.
Adicionar uma fonte nova será registrar mais uma entrada em `criarContainer.ts`; a tela de
Ajustes deve listar as opções lendo a fábrica, para que uma fonte nova apareça na interface sem
alteração.

### Outros padrões planejados

| Padrão | Onde será aplicado | Papel |
|---|---|---|
| **Adapter** | `AdaptadorSensorSimulado`, `AdaptadorSensorHttp` | Vão adaptar duas fontes de dados diferentes (gerador local, HTTP/BLE) ao mesmo contrato `LeitorDeSensor`/`MonitorDeSensor`. |
| **Repository** | `RepositorioDePlantasAsyncStorage`, `RepositorioDePreferenciasAsyncStorage`, `RepositorioDeCatalogoLocal` | Vão esconder o armazenamento (AsyncStorage / JSON local) atrás de uma interface de domínio orientada a coleção. |
| **Data Mapper** | `MapeadorDePlanta`, `MapeadorDeRespostaDoSensor`, `MapeadorDeEspecie` | Vão traduzir entre o formato bruto (JSON/armazenamento) e os modelos de domínio, separando serialização de regra de negócio. |
| **Facade** | `AvaliadorDoJardim` | Vai oferecer uma única operação (`avaliarTodas`/`avaliarUma`) que esconde a orquestração entre repositório de plantas, catálogo, sensor e avaliador de cuidados. |
| **Dependency Injection / Composition Root** | `src/composicao/criarContainer.ts` | Vai concentrar num único lugar a criação de instâncias concretas e a injeção delas via construtor nos casos de uso — nenhuma classe de domínio ou aplicação deve usar `new` sobre uma implementação de infraestrutura. |