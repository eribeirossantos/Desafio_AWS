# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 13 de Janeiro de 2026
**Empresa:** Abstergo Industries 
**Responsável:** [Eduardo Ribeiro]

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, com foco na migração estratégica para a nuvem. O objetivo do projeto foi selecionar 3 serviços fundamentais da AWS que garantam alta disponibilidade, segurança de dados sensíveis e, primordialmente, a **diminuição de custos imediatos** através do modelo de pagamento conforme o uso.

## Descrição do Projeto
O projeto de implementação foi estruturado em três pilares: armazenamento inteligente, computação eficiente e banco de dados de alta performance. Abaixo, detalhamos as etapas e ferramentas escolhidas:

### Etapa 1: Otimização de Armazenamento
- **Ferramenta:** Amazon S3 Intelligent-Tiering
- **Foco da ferramenta:** Gestão automática de custos de armazenamento de objetos.
- **Descrição de caso de uso:** A Abstergo Industries lida com grandes volumes de dados de pesquisas clínicas e registros laboratoriais (arquivos de 60GB-80GB). Como nem todos os dados são acessados diariamente, o Intelligent-Tiering moverá automaticamente os arquivos menos utilizados para camadas de custo reduzido. Isso elimina a necessidade de gestão manual e evita que a empresa pague valores altos por dados "frios".



### Etapa 2: Eficiência Computacional
- **Ferramenta:** AWS Fargate
- **Foco da ferramenta:** Mecanismo de computação serverless para containers.
- **Descrição de caso de uso:** Para hospedar as APIs de serviços de entrega e logística de medicamentos, utilizaremos o Fargate. Ele permite que a empresa execute suas aplicações sem a necessidade de gerenciar ou pagar por servidores (EC2) ociosos. O custo é calculado estritamente sobre os recursos de CPU e memória consumidos durante o processamento.

### Etapa 3: Agilidade em Dados
- **Ferramenta:** Amazon DynamoDB
- **Foco da ferramenta:** Banco de dados NoSQL serverless de baixa latência.
- **Descrição de caso de uso:** Implementado para gerenciar o inventário global e o rastreamento de lotes de medicamentos. Por ser um serviço totalmente gerenciado e sem servidor, o DynamoDB escala horizontalmente para suportar milhões de consultas durante picos de demanda sem necessidade de intervenção técnica.

## Conclusão
A implementação das ferramentas **S3 Intelligent-Tiering, AWS Fargate e Amazon DynamoDB** na Abstergo Industries resultará em uma infraestrutura moderna, resiliente e financeiramente otimizada. Espera-se que a adoção do modelo *Serverless* e de armazenamento inteligente reduza drasticamente o desperdício com recursos ociosos.

## Anexos

### Anexo A: Projeção de Economia Mensal (Estimativa)

| Recurso | Custo Datacenter Local | Custo AWS Estimado | Economia |
| :--- | :--- | :--- | :--- |
| Armazenamento (80TB) | R$ 15.000,00 | R$ 4.500,00 | - 70% |
| Servidores (APIs) | R$ 8.000,00 | R$ 2.200,00 | - 72% |
| Banco de Dados | R$ 5.500,00 | R$ 1.100,00 | - 80% |
| **TOTAL** | **R$ 28.500,00** | **R$ 7.800,00** | **72.6%** |

### Anexo B: Guia de Conformidade e Segurança
1. **Criptografia:** Ativação nativa de AES-256 para dados em repouso no S3 e DynamoDB.
2. **Isolamento de Rede:** Uso de VPC (Virtual Private Cloud) para garantir que o tráfego de dados sensíveis não trafegue pela internet pública.
3. **Auditoria:** Integração com AWS CloudTrail para registro de logs de acesso para conformidade com normas farmacêuticas (FDA/ANVISA).

### Anexo C: Plano de Monitoramento via AWS Budgets
Para evitar surpresas no faturamento, foram configurados os seguintes alertas:
* **Alerta de 50% do Orçamento:** Notificação preventiva ao administrador.
* **Alerta de 80% do Orçamento:** Notificação para revisão de demanda ao Gerente Financeiro.
* **Alerta de 100% do Orçamento:** Gatilho para análise imediata de uso de recursos.

---
**Assinatura do Responsável pelo Projeto:**

__________________________________________
**[Eduardo Ribeiro / Arquiteto de Sistemas]**
