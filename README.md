# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 25/02/2026  
**Empresa:** Abstergo Industries  
**Responsável:** Ariosto Borges Leal  

---

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado por **Ariosto Borges Leal**. O objetivo do projeto foi elencar 3 serviços AWS com foco na **redução imediata de custos**, além de aumentar a eficiência operacional e a escalabilidade da infraestrutura.

---

## Descrição do Projeto

### Etapa 1: AWS Lambda
- **Foco da ferramenta:** Processamento serverless e automatização de tarefas.  
- **Descrição de caso de uso:** Implementação de funções Lambda para processar logs automaticamente, sem necessidade de manter instâncias EC2 ativas. Isso reduz custos de infraestrutura, já que o pagamento ocorre apenas pelo tempo de execução das funções. A empresa passou a ter maior agilidade no tratamento de dados e escalabilidade automática conforme o volume de logs.

### Etapa 2: Amazon S3
- **Foco da ferramenta:** Armazenamento de objetos escalável e econômico.  
- **Descrição de caso de uso:** Utilizado para armazenar arquivos de vídeo, documentos e logs processados pelo Lambda. O S3 substituiu soluções locais de armazenamento, reduzindo custos de manutenção e aumentando a durabilidade dos dados. Foi configurado ciclo de vida para mover dados antigos para classes de menor custo (como S3 Glacier), otimizando ainda mais os gastos.

### Etapa 3: Amazon RDS
- **Foco da ferramenta:** Banco de dados relacional gerenciado.  
- **Descrição de caso de uso:** Implementação de RDS para hospedar o banco de dados corporativo, eliminando a necessidade de gerenciamento manual de servidores de banco de dados. Isso reduziu custos com administração, aumentou a confiabilidade e garantiu escalabilidade automática. A empresa passou a ter backups automáticos, alta disponibilidade e segurança integrada.

---

## Conclusão

A implementação dos serviços **AWS Lambda, Amazon S3 e Amazon RDS** na empresa **Abstergo Industries** trouxe benefícios imediatos como:

- Redução significativa de custos com servidores, graças ao uso de Lambda em vez de EC2.  
- Maior escalabilidade e flexibilidade para atender demandas variáveis.  
- Aumento da segurança e confiabilidade dos sistemas.  
- Otimização do armazenamento e do gerenciamento de dados.  

Recomenda-se a continuidade da utilização dos serviços implementados e a avaliação futura de tecnologias complementares, como **Amazon CloudFront** (para distribuição de conteúdo com baixa latência) e **AWS Glue** (para ETL e integração de dados), que podem ampliar ainda mais a eficiência e a produtividade da empresa.

---

## Fluxo Visual Simplificado

```plaintext
Logs → Amazon S3 → AWS Lambda → Amazon RDS

## 📘 Guia de boas práticas do Amazon S3

- **Organização:** Estruture os objetos em pastas lógicas usando *prefixos* (ex.: `logs/2026/fevereiro/`).  
- **Classes de armazenamento:** Utilize **S3 Intelligent-Tiering** quando não souber o padrão de acesso, e **S3 Glacier** para arquivamento de longo prazo.  
- **Segurança:** Configure políticas de bucket e use **IAM roles** para acesso seguro.  
- **Ciclo de vida:** Defina regras para mover dados antigos para classes mais baratas automaticamente.  
- **Backup e redundância:** Aproveite a durabilidade de 99,999999999% (11 noves) e replicação entre regiões, se necessário.  

---

## 📗 Documento simples sobre AWS Lambda

- **O que é:** Serviço *serverless* que executa código em resposta a eventos, sem necessidade de gerenciar servidores.  
- **Caso de uso:** Processamento automático de logs que chegam ao S3. Cada upload de log dispara uma função Lambda que analisa, transforma ou envia os dados para o RDS.  
- **Custos:** Paga apenas pelo tempo de execução e quantidade de requisições, reduzindo gastos fixos.  
- **Boas práticas:**  
  - Funções pequenas e focadas.  
  - Monitoramento com **CloudWatch Logs**.  
  - Uso de variáveis de ambiente para configuração.  

---

## 📙 Manual simples do Amazon RDS

- **O que é:** Banco de dados relacional gerenciado (MySQL, PostgreSQL, Oracle, SQL Server, MariaDB).  
- **Caso de uso:** Armazenar dados estruturados processados pelo Lambda, como relatórios de logs e informações corporativas.  
- **Benefícios:**  
  - Backups automáticos.  
  - Alta disponibilidade com Multi-AZ.  
  - Escalabilidade vertical e horizontal.  
- **Boas práticas:**  
  - Definir parâmetros de performance com **Parameter Groups**.  
  - Usar **Read Replicas** para consultas pesadas.  
  - Monitorar métricas com **CloudWatch**.  
  - Configurar segurança com **IAM** e **Security Groups**.  


