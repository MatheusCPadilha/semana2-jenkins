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

  
### Como executar

### Pré-requisitos
- Docker instalado
- Porta 8080 disponível

### Subindo o Jenkins
```bash
docker run -d \
  --name jenkins \
  -p 8080:8080 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:lts
```

### Executando o pipeline
1. Acesse `http://localhost:8080`
2. Crie um novo item do tipo **Pipeline**
3. Cole o conteúdo do `Jenkinsfile` deste repositório
4. Clique em **Build Now**
