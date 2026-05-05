# 🚀 Como Conectar com GitHub

Seu repositório local foi criado com sucesso! Agora siga estes passos:

## Passo 1: Criar repositório no GitHub

1. Acesse https://github.com
2. Clique em "New" (botão verde)
3. Nome: **portfolio**
4. Descrição: "Portfólio pessoal - Kelly Teixeira"
5. Escolha **Public**
6. NÃO selecione "Initialize this repository"
7. Clique em "Create repository"

## Passo 2: Executar no Terminal

Após criar, execute estes comandos:

```bash
cd "/home/kelly/Área de trabalho/Portfolio"

# Renomear para 'main'
git branch -M main

# Conectar com GitHub (substitua 'Kell22-mkt' pelo seu usuário se necessário)
git remote add origin https://github.com/Kell22-mkt/portfolio.git

# Enviar arquivos
git push -u origin main
```

## Passo 3: Verificar Conexão

```bash
git remote -v
```

## 🎉 Pronto!

Seu portfólio está no GitHub!
https://github.com/Kell22-mkt/portfolio

