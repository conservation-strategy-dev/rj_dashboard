# Guia de Deploy no GitHub Pages

## Passo a passo:

### 1. Criar repositório no GitHub
- Acesse https://github.com/new
- Nome sugerido: `rio-censo-2022` ou `dashboard-rio`
- Marque como "Public"
- NÃO marque "Initialize with README" (já temos um)
- Clique em "Create repository"

### 2. Upload dos arquivos

**Opção A - Via interface web (mais fácil):**
1. Na página do repositório recém-criado, clique em "uploading an existing file"
2. Arraste TODOS os arquivos desta pasta
3. Escreva uma mensagem de commit (ex: "Initial commit")
4. Clique em "Commit changes"

**Opção B - Via Git (linha de comando):**
```bash
cd Dashboard_GitHub
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/NOME-DO-REPO.git
git push -u origin main
```

### 3. Ativar GitHub Pages
1. No repositório, clique em "Settings"
2. No menu lateral, clique em "Pages"
3. Em "Source", selecione "Deploy from a branch"
4. Em "Branch", selecione "main" e pasta "/ (root)"
5. Clique em "Save"
6. Aguarde 1-2 minutos

### 4. Acessar o site
Seu site estará disponível em:
```
https://SEU-USUARIO.github.io/NOME-DO-REPO/
```

O link exato aparecerá na página de Settings > Pages após o deploy.

## ⚠️ Importante:
- O deploy pode levar alguns minutos na primeira vez
- Se o site não carregar, verifique se o GitHub Pages está ativado
- Qualquer mudança futura: basta fazer upload dos arquivos novamente

## 🎉 Pronto!
Seu dashboard estará online e acessível para qualquer pessoa!
