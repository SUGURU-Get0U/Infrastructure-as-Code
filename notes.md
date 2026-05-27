# Relatório Técnico de Infraestrutura: Orquestração Cloud-Native, Redes e Segurança
**Curso:** Engenharia de Computação / Ciência da Computação (PUCPR)  
**Estudante:** Eduardo de Oliveira Ellwanger  
**Abordagem:** Virtualização Tradicional + Arquitetura baseada em Microserviços (Kubernetes)

---

## 1. Cenário da Atividade e Escopo Tecnológico

O objetivo primordial desta atividade laboratorial consistiu no provisionamento de um ecossistema de servidores de rede dentro de um ambiente virtualizado Linux (Lubuntu no VMware), contemplando os seguintes serviços:
* **Banco de Dados:** PostgreSQL (Armazenamento relacional de dados de telemetria)
* **Broker MQTT:** Eclipse Mosquitto (Mensageria assíncrona para IoT)
* **Serviço Customizado (Item 12):** API REST desenvolvida em Python/Flask para recepção de payloads de sensores industriais.

### Diferencial Estratégico: Abordagem DevOps
Em vez de adotar o modelo tradicional *bare-metal* (instalações manuais e descentralizadas via `apt`), a arquitetura foi desenhada sob os conceitos modernos de **Infraestrutura como Código (IaC)** e **Conteinerização**. Utilizou-se o **K3s**—uma distribuição altamente leve e otimizada do Kubernetes—para orquestrar as aplicações em uma estrutura centralizada, tolerante a falhas (Self-Healing) e de rápida replicação.

---

## 2. Diário de Bordo: Fundamentos Teóricos e Resolução de Problemas

Durante o ciclo de desenvolvimento, diversas barreiras de infraestrutura e dúvidas conceituais foram tratadas e superadas. Abaixo, detalha-se a fundamentação teórica que guiou essas resoluções.

### 2.1 Automação em Shell Linux (Decodificando a Instalação)
Para iniciar o cluster K3s, executou-se o seguinte pipeline de comandos automatizados:
```bash
curl -sfL [https://get.k3s.io](https://get.k3s.io) | sh -