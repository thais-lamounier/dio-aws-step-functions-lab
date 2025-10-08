# 🚀 Desafio AWS Step Functions – DIO

Repositório criado para documentar o **laboratório de workflows automatizados com AWS Step Functions**, proposto na formação da DIO.  
O objetivo é consolidar os conceitos aprendidos, aplicando-os em um ambiente prático e registrando o processo de desenvolvimento.

---

## 🎯 Objetivo do Desafio

Demonstrar o uso das **AWS Step Functions** para a criação de fluxos de trabalho automatizados, integrando serviços como **AWS Lambda** e **Amazon S3**, de forma orquestrada e observável.

---

## ⚙️ Tecnologias Utilizadas

- **AWS Step Functions** – Orquestração do workflow  
- **AWS Lambda** – Execução de funções serverless  
- **Amazon S3** – Armazenamento de arquivos de entrada e saída  
- **Amazon CloudWatch** – Monitoramento e logs  
- **Git e GitHub** – Versionamento e documentação técnica  

---

## 🧱 Estrutura do Repositório

- **README.md** → documentação detalhada do desafio  
- **/images** → capturas de tela e diagramas  
- **/src** → código-fonte e definições da máquina de estados  

---

## 🚀 Passo a Passo da Implementação

### 1️⃣ Criação da Função Lambda
Criei uma função simples em Python para processar uma entrada JSON e retornar uma mensagem de confirmação.

Exemplo:
```python
def lambda_handler(event, context):
    name = event.get("name", "usuário")
    return {"message": f"Execução concluída com sucesso, {name}!"}

### 2️⃣ Definição da Máquina de Estados
Utilizei o console do AWS Step Functions para definir o fluxo em JSON:

{
  "Comment": "Exemplo de workflow com Step Functions",
  "StartAt": "ExecutarLambda",
  "States": {
    "ExecutarLambda": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGIAO:ID_DA_CONTA:function:NomeDaFuncao",
      "End": true
    }
  }
}

### 3️⃣ Teste e Execução
Realizei a execução do workflow com uma entrada de teste:

{ "name": "Thais" }

O resultado retornado foi exibido corretamente no console, validando a integração.

### 4️⃣ Monitoramento
Verifiquei os logs no CloudWatch para confirmar a execução bem-sucedida e o tempo de processamento.

### 📈 Resultados e Aprendizados
- Compreendi na prática como Step Functions simplifica a orquestração de múltiplos serviços.
- Reforcei boas práticas de documentação e uso de GitHub para projetos técnicos.
- Ganhei mais clareza sobre como monitorar fluxos serverless e depurar erros via CloudWatch.

### 🖼️ Capturas de Tela

| Diagrama do Workflow                        | Execução no Console                        |
| ------------------------------------------- | ------------------------------------------ |
| ![Workflow](./images/diagrama-workflow.png) | ![Execução](./images/execucao-exemplo.png) |

### 🔗 Referências

- AWS Step Functions – Documentação Oficial
- Formação AWS – DIO
- GitHub Markdown Guide
- AWS Lambda Documentation

### 📚 Autor: Thais
### 📅 Data: Outubro/2025
### 🧩 Desafio: DIO – Automação de Workflows com AWS Step Functions


---

