# 🚀 Desafio AWS Step Functions – DIO

Repositório criado para documentar o **laboratório de workflows automatizados com AWS Step Functions**, proposto na formação da DIO.  
O objetivo é consolidar os conceitos aprendidos, aplicando-os em um ambiente prático e registrando o processo de desenvolvimento.

---

## 🎯 Objetivo do Desafio

Criar um **workflow serverless** que automatiza a **listagem, cópia e processamento de dados armazenados no Amazon S3**, utilizando o **AWS Step Functions** para orquestrar as etapas e o **AWS Lambda** para o processamento distribuído.

O fluxo exemplifica um cenário de ingestão e tratamento de dados do NOA (National Oceanic and Atmospheric Administration), com controle de paginação, cópias paralelas e execução distribuída.

---

## ⚙️ Tecnologias Utilizadas

- **AWS Step Functions** – Orquestração do fluxo principal  
- **Amazon S3** – Armazenamento e gerenciamento dos objetos  
- **AWS Lambda** – Execução das funções de cópia, processamento e redução dos resultados  
- **Amazon CloudWatch** – Monitoramento e logs de execução  
- **AWS IAM** – Controle de permissões e papéis de execução  

---

## 🚀 Passo a Passo da Implementação

1. **CheckBucketContents (`Amazon S3: ListObjectsV2`)**  
   Lista os objetos existentes no bucket de origem.

2. **Choice State**  
   Verifica se há dados disponíveis.  
   - Se o número de objetos for suficiente (`%States.input >= 1%`), inicia a cópia.  
   - Caso contrário, segue para o processamento direto.

3. **ListObjectsInNoaBucket (`Amazon S3: ListObjectsV2`)**  
   Lista os objetos do bucket que contém os dados do NOA.

4. **Distributed S3 copy NOA Data (Map)**  
   Executa a **cópia distribuída** dos arquivos usando o estado `Map` para processar cada objeto individualmente:
   - **CopyObject (`Amazon S3: Copy`)**  

5. **Has next page? (Choice)**  
   Verifica se há mais páginas de objetos (`$exists($states.input.NextCont)`):
   - Se houver, repete a listagem com **ListObjectsInNoaBucket with pagir**.  
   - Se não, segue para o processamento.

6. **ProcessNOAAData (Map)**  
   Processa os arquivos copiados em paralelo, executando uma função Lambda responsável pela transformação dos dados:
   - **Lambda Invoke (`AWS Lambda: Invoke`)**

7. **Reducer (`AWS Lambda`)**  
   Consolida os resultados processados e finaliza o fluxo de execução.

---

### 🖼️ Captura de Tela

![Fluxo da Step Function](dio-aws-step-functions-lab/images/stepfunctions_graph.png)

*(Fluxo completo da Step Function responsável por listar, copiar e processar os dados do NOA.)*

---

### 🔗 Referências

- [AWS Step Functions – Documentação Oficial](https://docs.aws.amazon.com/step-functions/)
- [Formação AWS – DIO](https://www.dio.me/)
- [GitHub Markdown Guide](https://www.markdownguide.org/)
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/)

---

### 📚 Autor: Thais  
### 📅 Data: Outubro/2025  
### 🧩 Desafio: DIO – Automação de Workflows com AWS Step Functions
