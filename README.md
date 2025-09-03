# ☁️ Guia Básico - AWS CloudShell 🚀  

Bem-vindo(a) ao meu guia de **AWS CloudShell**!  
Aqui você vai aprender a usar o **terminal integrado da AWS**, que já vem com **AWS CLI**, Python, Node.js e Bash, sem precisar instalar nada no computador.  

---

## 🔹 O que é o AWS CloudShell?  

O **CloudShell** é um ambiente de shell baseado em navegador para interagir com os serviços da AWS usando linha de comando.  

| 💡 Recursos incluídos       | ⚙️ Descrição |
|-----------------------------|--------------|
| ✅ **AWS CLI v2**           | Interface de linha de comando da AWS pronta para uso |
| ✅ **Python, Node.js, Bash**| Linguagens e shells prontos para executar scripts |
| ✅ **Armazenamento persistente** | 1 GB para seus arquivos |
| ✅ **Configuração automática**   | Usa suas credenciais da conta AWS |

---

## 🖥️ Comandos Básicos de Terminal  

### 🔹 Navegação  

| Comando | Explicação |
|---------|------------|
| `pwd`        | Mostra o diretório atual |
| `ls`         | Lista arquivos e pastas |
| `cd pasta/`  | Entra em uma pasta chamada **pasta** |
| `cd ..`      | Volta um nível na hierarquia de pastas |

### 🔹 Manipulação de arquivos  

| Comando | Explicação |
|---------|------------|
| `mkdir meu-projeto`             | Cria uma pasta chamada **meu-projeto** |
| `echo "Olá CloudShell" > a.txt` | Cria o arquivo **a.txt** com o texto "Olá CloudShell" |
| `cat a.txt`                     | Mostra o conteúdo do arquivo **a.txt** |
| `rm a.txt`                      | Remove o arquivo **a.txt** |
| `touch arquivo.txt`             | Cria um arquivo vazio chamado **arquivo.txt** |
| `cp arquivo.txt copia.txt`      | Copia arquivo.txt para copia.txt |
| `mv arquivo.txt pasta/`         | Move arquivo.txt para a pasta especificada |

### 🔹 Verificar versões instaladas  

| Comando | Explicação |
|---------|------------|
| `aws --version`     | Mostra a versão do AWS CLI |
| `python3 --version` | Mostra a versão do Python 3 |
| `node --version`    | Mostra a versão do Node.js |
| `bash --version`    | Mostra a versão do Bash |

> 💡 **Dica:** Sempre verifique as versões antes de rodar scripts ou comandos AWS CLI.

---

## ☁️ Comandos AWS CLI no CloudShell  

### 🔹 S3

| Comando | Explicação |
|---------|------------|
| `aws s3 ls` | Lista todos os buckets S3 |
| `aws s3 mb s3://nome-bucket` | Cria um bucket S3 |
| `aws s3 rb s3://nome-bucket --force` | Remove bucket S3 e arquivos dentro |
| `aws s3 cp arquivo.txt s3://nome-bucket/` | Envia arquivo para o bucket |
| `aws s3 cp s3://nome-bucket/arquivo.txt .` | Baixa arquivo do bucket |
| `aws s3 sync ./pasta s3://nome-bucket/` | Sincroniza pasta local com bucket |

### 🔹 EC2

| Comando | Explicação |
|---------|------------|
| `aws ec2 describe-instances` | Mostra informações de todas as instâncias EC2 |
| `aws ec2 start-instances --instance-ids i-1234567890abcdef0` | Inicia uma instância EC2 |
| `aws ec2 stop-instances --instance-ids i-1234567890abcdef0` | Para uma instância EC2 |
| `aws ec2 terminate-instances --instance-ids i-1234567890abcdef0` | Termina uma instância EC2 |
| `aws ec2 describe-key-pairs` | Lista pares de chaves configurados |

### 🔹 IAM

| Comando | Explicação |
|---------|------------|
| `aws iam list-users` | Lista todos os usuários IAM |
| `aws iam list-roles` | Lista todos os papéis (roles) IAM |
| `aws iam get-user` | Mostra informações do usuário atual |
| `aws iam create-user --user-name NovoUsuario` | Cria um novo usuário IAM |
| `aws iam delete-user --user-name NovoUsuario` | Remove um usuário IAM |

### 🔹 Lambda

| Comando | Explicação |
|---------|------------|
| `aws lambda list-functions` | Lista todas as funções Lambda |
| `aws lambda invoke --function-name MinhaFuncao output.txt` | Executa função Lambda e salva saída em arquivo |
| `aws lambda create-function --function-name MinhaFuncao --runtime python3.9 --handler lambda_function.lambda_handler --role arn:aws:iam::123456789012:role/MinhaRole` | Cria uma nova função Lambda |
| `aws lambda delete-function --function-name MinhaFuncao` | Deleta função Lambda |

### 🔹 CloudWatch

| Comando | Explicação |
|---------|------------|
| `aws cloudwatch describe-alarms` | Lista alarmes do CloudWatch |
| `aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --start-time 2025-09-01T00:00:00 --end-time 2025-09-03T00:00:00 --period 3600 --statistics Average` | Mostra uso médio de CPU das instâncias |

### 🔹 RDS

| Comando | Explicação |
|---------|------------|
| `aws rds describe-db-instances` | Lista instâncias RDS |
| `aws rds start-db-instance --db-instance-identifier minha-db` | Inicia instância RDS |
| `aws rds stop-db-instance --db-instance-identifier minha-db` | Para instância RDS |

### 🔹 Route 53

| Comando | Explicação |
|---------|------------|
| `aws route53 list-hosted-zones` | Lista zonas hospedadas |
| `aws route53 list-resource-record-sets --hosted-zone-id Z123456ABCDEFG` | Lista registros de DNS da zona |

### 🔹 VPC

| Comando | Explicação |
|---------|------------|
| `aws ec2 describe-vpcs` | Lista todas as VPCs |
| `aws ec2 describe-subnets` | Lista subnets existentes |
| `aws ec2 describe-security-groups` | Lista grupos de segurança |
| `aws ec2 create-security-group --group-name MeuSG --description "Grupo teste"` | Cria grupo de segurança |
| `aws ec2 authorize-security-group-ingress --group-name MeuSG --protocol tcp --port 22 --cidr 0.0.0.0/0` | Permite acesso SSH (porta 22) |

---

## 📚 Exemplos Práticos com Scripts  

### 🔹 Criar e gerenciar arquivos  

| Comando | Explicação |
|---------|------------|
| `echo "Estudando AWS CloudShell 🚀" > estudo.txt` | Cria o arquivo **estudo.txt** com o texto |
| `cat estudo.txt` | Mostra o conteúdo do arquivo **estudo.txt** |

### 🔹 Automatizar tarefas com scripts  

Crie um script chamado `listar-s3.sh`:

```bash
#!/bin/bash
echo "Listando todos os buckets S3:"  # Mostra mensagem no terminal
aws s3 ls                             # Lista todos os buckets S3
```

### 🔹 Tornar o script executável e rodar

| Comando                | Explicação                                |
|------------------------|------------------------------------------|
| `chmod +x listar-s3.sh` | Dá permissão de execução ao script       |
| `./listar-s3.sh`        | Executa o script                         |

> 💡 **Dica:** Scripts ajudam a automatizar tarefas repetitivas e acelerar seu fluxo de trabalho.

---

### 🔹 Comandos adicionais CloudShell

| Comando          | Explicação                                      |
|-----------------|-------------------------------------------------|
| `history`        | Mostra o histórico de comandos usados         |
| `clear`          | Limpa a tela do terminal                        |
| `top`            | Mostra processos em execução e uso de memória |
| `df -h`          | Mostra espaço em disco disponível             |
| `du -sh pasta/`  | Mostra o tamanho da pasta especificada        |
| `wget <URL>`     | Baixa arquivos da internet                     |
| `curl <URL>`     | Faz requisições HTTP e mostra o retorno       |

---

### 🔹 Publicar no GitHub

Se quiser salvar seu trabalho no GitHub:

| Comando                 | Explicação                        |
|-------------------------|----------------------------------|
| `git clone <URL>`       | Clona o repositório             |
| `git add .`             | Adiciona arquivos para commit   |
| `git commit -m "Mensagem"` | Cria o commit                   |
| `git push origin main`  | Envia para o GitHub             |

---
---

### 🤝 Contribuições

Este guia é **aberto e colaborativo**!  

Se você quiser adicionar exemplos, melhorias ou corrigir algo, siga os passos abaixo:

| Ação | Explicação |
|------|------------|
| Abrir um Pull Request | Envie suas alterações para análise antes de serem incorporadas ao guia |
| Sugerir melhorias | Use Issues para sugerir novos exemplos ou melhorias no conteúdo |
| Adicionar exemplos | Contribua com novos comandos, scripts ou dicas práticas |

> 💡 **Dica:** Ao contribuir, mantenha o padrão de formatação e tabelas do guia para manter a consistência.

### ✨ Criado por **Geovanna Nunes**
