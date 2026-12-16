# 🐾 PetConnect

Projeto de arquitetura cloud serverless na AWS para uma plataforma que conecta pet shops a profissionais de banho e tosa.

> Projeto de arquitetura de soluções em nuvem, desenvolvido em equipe no curso da Escola da Nuvem.

## O problema

O setor de banho e tosa sofre com informalidade, vagas divulgadas de forma dispersa e falta de um histórico verificável. Pet shops contratam com risco, e profissionais têm dificuldade de comprovar sua qualificação.

## A solução

- Perfis para profissionais e pet shops
- Publicação de vagas, serviços e portfólios
- Busca por localização, experiência e reputação
- Agendamento de serviços
- Avaliação mútua de 1 a 5 estrelas

**MVP:** avaliação mútua, agendamento, publicação de vagas e serviços, e filtros de busca.

## Arquitetura (região sa-east-1)

![Diagrama da arquitetura do PetConnect](arquitetura.png)

## Decisões de arquitetura

| Serviço | Papel |
|---|---|
| Route 53 | DNS da aplicação |
| CloudFront | Entrega do front-end e acesso à API |
| WAF e Shield Standard | Proteção contra ataques web e DDoS |
| Cognito | Cadastro, login e controle de acesso |
| API Gateway e Lambda | Back-end sem gerenciamento de servidores |
| DynamoDB | Usuários, agendamentos, avaliações e metadados |
| S3 | Front-end e imagens dos portfólios |
| Rekognition | Moderação e rotulagem de imagens |
| EventBridge | Fluxos orientados a eventos |
| SES | Envio de e-mails de confirmação |

## Planejamento

O trabalho foi dividido em 5 sprints e acompanhado em um quadro no Trello: problema e usuários, objetivos, requisitos, protótipos e arquitetura.

## Evoluções possíveis

- Observabilidade com CloudWatch
- Permissões IAM de menor privilégio
- Estimativa de custos com a AWS Pricing Calculator
- Integração de pagamentos

