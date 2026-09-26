<img width="250" height="250" alt="logo" src="https://github.com/user-attachments/assets/5da2dbce-2841-488a-8ae3-0922e75058d2" />

Monitoramento inteligente de plantas por área — temperatura, umidade do ar e luminosidade, em qualquer ambiente.

***
## O Projeto
O FitoSfera é uma solução de monitoramento inteligente para jardins e ambientes com plantas, sejam eles internos, externos ou mistos. Ao invés de acompanhar planta por planta, o sistema organiza o monitoramento por zonas, permitindo que qualquer quantidade de plantas seja acompanhada de forma flexível. Usando sensores de temperatura, umidade do ar e luminosidade em um dado ambiente, o FitoSfera centraliza as condições ambientais em tempo real, facilitando identificar rapidamente zonas com pouca luz, ar seco demais ou temperaturas fora do ideal, além de outras informações úteis que auxiliam no cuidado geral do jardim.

## Resumo do sistema
 
- **Plataforma:** app Android nativo, distribuído via Expo (sem versão iOS/web).
- **Sem servidor:** todo o estado fica no próprio aparelho; a única comunicação externa é com o
  sensor, na rede local.
- **Arquitetura planejada:** hexagonal (portas e adaptadores), em quatro camadas concêntricas:
  a dependência deverá sempre apontar para dentro, em direção ao núcleo.

## Páginas de definição da arquitetura

- [Visão Geral](Visão-Geral)
- [Detalhamento dos Módulos](Detalhamento-dos-Módulos)
- [Diagrama de Implantação](Diagrama-de-Implantação)
- [Definição Tecnológica](Definição-Tecnológica)

## Membros da equipe
* Felipe Gabriel 
* Gabriel Araújo
* Lucas Vilarinho
* Matheus Carneiro

## Aba de projeto
- [Product Backlog](https://github.com/orgs/ES2-UFPI/projects/119/views/2)