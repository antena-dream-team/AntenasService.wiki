# Ferramentas Devops do Antenas Service

## CircleCI
CircleCI é uma ferramenta de CI/CD com enorme comunidade e inúmeras facilitações para controle flexível de um ambiente focando em velocidade do time. Possui diversas integrações nativas, suporte a tecnologias novas e o conceito de orbs (pacotes de código pronto feitos pelo CircleCI, parceiros ou comunidade) que facilitam integração com terceiros (AWS, Telegram, etc).

O arquivo de configuração do projeto se encontra dentro da pasta .circleci/config.yml do projeto.

![CircleCI](https://avatars3.githubusercontent.com/u/1231870?s=280&v=4)
## SonarCloud
O SonarCloud é um serviço em nuvem oferecido pela SonarSource e baseado no SonarQube. O SonarQube é uma plataforma open source amplamente adotada para inspecionar continuamente a qualidade do código-fonte e detectar bugs, vulnerabilidades e "code smells" em mais de 20 linguagens de programção.

O SonarCloud lê métricas do código fonte da aplicação enviadas para o serviço para montar um painel para expor as métricas daquele código e através de um mínimo aceitável (Quality Gates) ele te diz onde estão possíveis bugs, "code smells" e outras variáveis
![SonarCloud](https://i.imgur.com/W0TwZK2.png)

É necessário configurar adicionar uma  variável de ambiente no CircleCi: SONAR_TOKEN

Mais informações sobre o SonarCloud como ele analisa o código e detalhes da sua integração ao CircleCI
podem ser encontrados em sua [documentação oficial](https://sonarcloud.io/documentation/).

## Testes unitários
Teste unitário, basicamente é o teste da menor parte estável de um programa, e serve para garantir que aquele trecho de código sempre esteja funcionando como esperado. Em linguagens orientadas a objetos, essa menor parte do código pode ser um método de uma classe. Sendo assim, os testes unitários são aplicados a esses métodos, a partir da criação da classe de testes.

Para auxiliar os testes neste projeto, foi utilizado a ferramenta Mockito, que é um framework de mocking para uso em testes de unidade na linguagem Java. Ele possui uma API clara e simples. A curva de aprendizado é suave e ele possui uma documentação bastante útil.

Mock é como um objeto criado em tempo de execução, que devolve respostas pré-configuradas. Eles não são obrigatórios (ou mesmo desejados) em todas as circunstâncias; mocks são úteis em situações em que o código que desejamos testar possui dependências de outros objetos (outras classes da nossa aplicação, interfaces de terceiros, etc), e os detalhes dessas dependências não são importantes para o teste em questão. Queremos testar apenas o nosso código, e não depender do comportamento de outros objetos ou recursos de infraestrutura.

## CI
No continuous Integration CircleCI realiza o build a cada commit na master, para cada alteração feita na branch default (master), o pipeline:
* roda os testes

* executa o build do projeto

* builda uma Docker Image do projeto e disponibiliza a latest image no DokcerHub

## CD
O continuous delivery ainda está sendo evoluido no pipeline. A cloud escolhida foi Amazon Web Services por ser o player mais adotado pelo mercado. Possuí documentação amplamente extensa e enorme comunidade.
Após job de build ser executado com sucesso pelo CircleCi, com a latest image já atualizada no DockerHub, o job de publish aws é iniciado. 

* CircleCI executa acesso SSH na máquina AWS que deve ser previamente provisionada.

* Clona-se o repositório [AnteasInfra](https://github.com/antena-dream-team/AntenaInfra) e o comando docker-compose up --build é executado. 


_*Por momento a infra está baseada em docker-compose, mas futuramente planeja-se evoluir para docker swarm para  orquestração mais robusta._

## Feedback em tempo real para o Time com Telegram + CircleCI
O CircleCI provê integração nativa e de alta qualidade com o Slack, entretanto pelo time usar mais Telegram para se comunicar, o feedback em tempo real é executado no Telegram. Duas orbs foram usadas para isso no CircleCI:

* telegram: uniqueck/telegram-orb@0.0.1: Notifica quando o CI/CD começa.

* telegram_entry: woltsu/telegram@0.0.9: Notifica se algum job falhou ou passou.
 
É necessário configurar algumas variáveis de ambiente no CircleCi, como TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID, TELEGRAM_TOKEN, informações sobre criação de bots no telegram podem ser achadas na [documentação oficial](https://core.telegram.org/bots).

![Pipeline - build realizado com sucesso, deploy falhou](https://media.discordapp.net/attachments/714585106999935116/715751049230549022/Screenshot_from_2020-05-28_23.16.12.png?width=468&height=410)

