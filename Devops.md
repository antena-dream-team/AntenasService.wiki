# Ferramentas Devops do Antenas Service

## CircleCI
CircleCI é uma ferramenta de CI/CD com enorme comunidade e inúmeras facilitações para controle flexível de um ambiente focando em velocidade do time. Possui diversas integrações nativas, suporte a tecnologias novas e o conceito de orbs (pacotes de código pronto feitos pelo CircleCI, parceiros ou comunidade) que facilitam integração com terceiros (AWS, Telegram, etc).

O arquivo de configuração do projeto se encontra dentro da pasta .circleci/config.yml do projeto.

![CircleCI](https://avatars3.githubusercontent.com/u/1231870?s=280&v=4)
## SonarCloud

## Testes unitários

## CI
Para o Continuous Integration, o CircleCI realiza o build a cada commit na master, para cada alteração feita na branch default (master), o pipeline:
* roda os testes

* executa o build do projeto

* builda uma Docker Image do projeto e disponibiliza a latest image no DokcerHub
## CD

## Feedback em tempo real para o Time com Telegram + CircleCI

