# 🐼 Nossa Retrospectiva

Site estático (HTML + data.js + pasta fotos). Funciona no GitHub Pages sem instalar nada.

## Editar o conteúdo
- Tudo fica em `data.js`: nomes, data de início, bichinho, cor, memórias e álbum.
- Fotos ficam na pasta `fotos/` e são citadas em `data.js` (ex: `foto: "fotos/01.jpg"`).
- Para testar no computador, basta abrir `index.html` no navegador.

## Reduzir o tamanho das fotos (Linux, ImageMagick)
    sudo apt install imagemagick
    cd fotos && mogrify -auto-orient -resize "1280x1280>" -quality 82 *.jpg

## Publicar no GitHub Pages
1. Crie um repositório no GitHub (ex: `nossa-retrospectiva`).
2. Envie os arquivos (botão Add file > Upload files) ou use o git:
       git init && git add . && git commit -m "primeira versão"
       git branch -M main
       git remote add origin https://github.com/SEU_USUARIO/nossa-retrospectiva.git
       git push -u origin main
3. No repositório: Settings > Pages > Source: "Deploy from a branch" > Branch: `main` / `(root)` > Save.
4. Em 1 a 2 minutos o link fica em: https://SEU_USUARIO.github.io/nossa-retrospectiva/

## Atualizar depois
Edite `data.js` (no GitHub, abra o arquivo e clique no lápis ✏️) e faça commit. O site atualiza sozinho.


## ✏️ Editar direto no site (celular ou computador)
O botão **✏️ Editar** (canto de cima da página) abre um editor: nomes, data, bichinho, cor, memórias (com foto) e álbum.
Ao tocar em **💾 Salvar no site**, as mudanças são gravadas no repositório e o site atualiza sozinho em cerca de 1 minuto.

### Criar o código de acesso (uma vez, por quem criou o repositório)
1. GitHub > sua foto > Settings > Developer settings > Personal access tokens > **Fine-grained tokens** > Generate new token.
2. Repository access: **Only select repositories** > escolha só o repositório do site.
3. Permissions > Repository permissions > **Contents: Read and write**.
4. Expiration: o maior prazo disponível. Generate token e copie o código (`github_pat_...`).
5. Mande o código para ela em uma conversa privada. No site, ela toca em **✏️ Editar**, cola o código e entra. Fica guardado só no aparelho dela.

Observações:
- O código só dá acesso a este repositório. Se alguém perder ou vazar, apague o token no GitHub e crie outro.
- Se vocês dois editarem ao mesmo tempo, o editor avisa para recarregar a página antes de salvar.
- As alterações aparecem no GitHub como feitas pela conta dona do código.
- Depois da primeira vez que o editor salvar, o `data.js` passa a ser gerado pelo editor (os comentários de exemplo somem). Dá para editar à mão do mesmo jeito.

## Privacidade
No plano gratuito do GitHub o site é público: qualquer pessoa com o link abre. Escolha um nome de repositório
difícil de adivinhar e evite fotos ou textos que não queira deixar públicos.
