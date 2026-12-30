# 3RNO-DIGITAL

Website estático (HTML, CSS e JavaScript), sem dependências externas. Requer Node.js 18 ou superior.

## Executar no computador
    npm install
    npm run dev
Abra http://localhost:3000

## Publicar no GitHub
Crie um repositório vazio em github.com e, dentro desta pasta:

    git init
    git add .
    git commit -m "Site 3RNO-DIGITAL"
    git branch -M main
    git remote add origin https://github.com/SEU-UTILIZADOR/3rno-digital.git
    git push -u origin main

Em alternativa, use "uploading an existing file" no GitHub e arraste, a partir de um computador, os ficheiros E as pastas demos, public e scripts (não o ZIP). Confirme no GitHub que existe scripts/build.js antes de publicar no Vercel.

## Publicar no Vercel
1. Em vercel.com, escolha Add New > Project e importe o repositório.
2. Framework: Other. O ficheiro vercel.json já define o build (npm run build) e a pasta dist.
3. Clique em Deploy.

## Estrutura
- index.html: página principal
- demos/: três projectos demonstrativos
- public/css, public/js, public/images: estilos, funcionalidades e imagens
- scripts/: build e servidor local

## Notas
- O formulário não guarda dados: prepara a mensagem para envio pelo WhatsApp (+244 957 732 804). O número está em index.html, public/js/main.js e nas demonstrações.
- As fontes são carregadas do Google Fonts.
