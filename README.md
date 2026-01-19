# full-stack
Curso Treina - Aula Git Hub Git Bash

1. configuração inicial
# Define seu nome e e-mail
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@exemplo.com"

# Verifica as configurações
git config --list

2. iniciando um projeto
Do zero: git init (Cria a pasta .git no diretório atual).
De um link: git clone https://github.com (Copia o projeto para seu PC).

4. Sincronizando com git
# Conecta seu código local ao GitHub (só precisa fazer uma vez)
git remote add origin https://github.com

# Envia suas alterações (Push)
git push origin main

# Baixa as alterações de outros desenvolvedores (Pull)
git pull origin main


