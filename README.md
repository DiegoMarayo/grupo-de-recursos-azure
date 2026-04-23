# 📦 Criando um Grupo de Recursos no Azure

## 📌 O que é um Grupo de Recursos?
Um **Grupo de Recursos (Resource Group)** no Azure é um container lógico que organiza e gerencia recursos relacionados, como:
- Máquinas virtuais
- Bancos de dados
- Aplicações web
- Armazenamento

👉 Ele facilita o gerenciamento, monitoramento e controle de custos.

---

## ⚙️ Passo a passo para criar

### 🔹 1. Acessar o portal
- Entre no portal do Azure: https://portal.azure.com

---

### 🔹 2. Criar um novo Grupo de Recursos
- No menu, clique em **"Grupos de Recursos"**
- Clique em **"Criar"**

---

### 🔹 3. Configurar o Grupo
Preencha os campos:

- **Assinatura** → selecione sua conta (ex: Azure for Students)
- **Nome do Grupo** → ex: `rg-estudos-az900`
- **Região** → ex: East US

---

### 🔹 4. Revisar e criar
- Clique em **"Revisar + Criar"**
- Depois em **"Criar"**

👉 Em poucos segundos o grupo estará disponível.

---

## 📊 Boas práticas

- 📁 Use nomes padronizados (ex: `rg-dev`, `rg-prod`)
- 🌎 Escolha a região mais próxima dos usuários
- 🧹 Use o grupo para organizar recursos relacionados
- 💰 Facilita o controle de custos por projeto

---

## 🔐 Importância na prática

- Permite aplicar permissões (RBAC)
- Ajuda no controle de acesso
- Facilita a exclusão de vários recursos de uma vez

---

## 🎯 Conceitos importantes (AZ-900)

- Grupo de Recursos = organização lógica
- Todo recurso no Azure precisa estar dentro de um grupo
- Recursos podem ser movidos entre grupos
- Exclusão do grupo remove TODOS os recursos dentro dele
