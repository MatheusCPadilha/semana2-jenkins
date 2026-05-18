# Semana 2 - Automação de Pipelines com Jenkins e Docker

Este repositório contém o laboratório prático da Semana 2 focado em CI/CD e segurança.

## ecnologias Utilizadas
- Jenkins LTS (rodando em container Docker)
- Docker CLI (mapeado via `docker.sock`)
- Pipeline Declarativo (`Jenkinsfile`)

##  Desafios
- Comunicação segura entre o container do Jenkins e o host através do socket do Docker.
- Ajuste de dependências interno do container de forma ágil.
- Simulação de esteira com verificação de Hardening de Segurança.
