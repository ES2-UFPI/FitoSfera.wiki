# Diagrama de Implantação

O FitoSfera não terá servidor: será um único artefato de software (o app) rodando
inteiro no aparelho do usuário, com uma comunicação de rede opcional e local até o sensor. A
distribuição física planejada é a seguinte:

```mermaid
flowchart TB
    subgraph DEV["«device» Smartphone Android"]
        direction TB
        subgraph RT["«execution environment» Expo Go / development build"]
            APP["«artifact» FitoSfera.apk / bundle JS<br/>(apresentação + aplicação + domínio + infraestrutura)"]
        end
        FS["«artifact» AsyncStorage<br/>(armazenamento interno do aparelho — SQLite/arquivo)"]
        JSON["«artifact» catalogo-plantas.json<br/>(embutido no bundle)"]
        NOTIF["Sistema Android de notificações"]
        SCHED["Android WorkManager / AlarmManager<br/>(acionado por expo-background-task)"]

        APP -->|lê/grava| FS
        APP -->|lê| JSON
        APP -->|agenda/dispara| NOTIF
        SCHED -->|acorda a cada 3h| APP
    end

    subgraph REDE["Rede Wi-Fi local"]
        direction TB
        WIFI((Wi-Fi))
    end

    subgraph HW["«device» Sensor ambiental (ESP32 ou similar)"]
        direction TB
        API_HW["«artifact» Firmware do sensor<br/>expõe GET /leituras (HTTP/JSON)"]
    end

    APP -->|"HTTP GET /leituras (quando a fonte 'Sensor por Wi-Fi' está ativa)"| WIFI
    WIFI --> API_HW
```

## Descrição textual

- **Nó "Smartphone Android":** único nó de execução do sistema. Nele deve rodar o único artefato
  de software do projeto que é o próprio bundle React Native/Expo, contendo as quatro camadas da
  arquitetura ([Visão Geral](Visão-Geral)). Não está prevista distribuição em múltiplos
  processos, dado que telas, casos de uso, regras de domínio e adaptadores de infraestrutura vão
  compartilhar o mesmo runtime JavaScript.
- **Persistência local:** o app deverá gravar e ler o jardim do usuário
  (`RepositorioDePlantasAsyncStorage`) e as preferências (`RepositorioDePreferenciasAsyncStorage`)
  no **AsyncStorage**, que por baixo usa o armazenamento interno do próprio aparelho sem banco
  de dados externo nem backup em nuvem. O catálogo de espécies será um arquivo JSON embutido no
  bundle, sem necessidade de rede.
- **Notificações e tarefa periódica:** o app deve registrar lembretes no sistema de notificações
  do Android via `expo-notifications`, e a reavaliação do jardim a cada 30 minutos (intervalo de tempo ainda sendo decidido) será entregue ao
  agendador do sistema operacional (`expo-background-task`/`WorkManager`), que acorda o app
  mesmo em segundo plano.
- **Nó "Sensor ambiental":** único ponto de comunicação externa do sistema. Será um dispositivo
  de hardware (equipe de hardware do projeto) expondo um endpoint HTTP (`GET /leituras`) na
  mesma rede Wi-Fi doméstica do usuário.
- **Substituição por simulação:** enquanto o hardware não estiver pronto, o plano é atender esse
  mesmo nó lógico inteiramente dentro do smartphone, por um adaptador simulado, sem nenhuma
  comunicação de rede e por isso ele aparece como opcional no diagrama.