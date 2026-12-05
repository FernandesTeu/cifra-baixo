# Cifra para baixo: instalação no iPad

Esta pasta é um app web instalável (PWA). Depois de instalado, ele abre pelo ícone na tela de início, em tela cheia, e funciona sem internet. O repertório fica gravado no banco do próprio iPad (IndexedDB) e continua lá depois que você fecha o app.

O iPad não roda o app direto de um zip. A pasta precisa estar num endereço https, mas isso é feito uma vez só.

## 1. Publicar a pasta (escolha uma opção)

### Opção A: Netlify Drop (mais rápida, no computador)
1. Descompacte o zip. Vai aparecer a pasta `cifra-baixo`.
2. Abra https://app.netlify.com/drop e crie uma conta grátis.
3. Arraste a pasta `cifra-baixo` inteira para a página.
4. O Netlify gera um endereço, por exemplo `https://nome-aleatorio.netlify.app`. Copie esse endereço.
   - Em "Site configuration", você pode trocar o nome para algo como `cifra-baixo-mateus`.

### Opção B: GitHub Pages
1. Crie um repositório, por exemplo `cifra-baixo`.
2. Envie o conteúdo da pasta `cifra-baixo` (o `index.html` precisa ficar na raiz do repositório).
3. Em Settings → Pages, escolha "Deploy from a branch", depois `main` e `/ (root)`.
4. O endereço fica assim: `https://SEU-USUARIO.github.io/cifra-baixo/`.

## 2. Instalar no iPad
1. Abra o endereço no **Safari**. Tem que ser o Safari, não o Chrome.
2. Toque em **Compartilhar** (o quadrado com a seta) → **Adicionar à Tela de Início** → **Adicionar**.
3. Abra o app **pelo ícone** da tela de início. É essa versão que guarda o repertório.
4. Na primeira abertura, espere alguns segundos com internet. Depois disso ele funciona offline.

## 3. Uso no dia a dia
- **Abrir PDF ou .txt:** importa uma cifra. Use **/** no começo da linha para marcar as partes e os comentários.
- **Adicionar à revista:** guarda a música no repertório do iPad.
- **Abrir revista:** mostra o repertório em páginas. Passe o dedo para trocar de página. **A− / A+** mudam o tamanho da letra.
- **Baixar PDF:** abre o menu de compartilhar, onde dá para escolher "Salvar em Arquivos", AirDrop e outros destinos.

## 4. Compartilhar o repertório e fazer backup
- **Compartilhar repertório** (no quadro do repertório) gera um arquivo `.json` com todas as músicas, na ordem, com as marcações e os comentários. No iPad, abre o menu de compartilhar: escolha **Mail**, WhatsApp ou **Salvar em Arquivos**.
- Quem recebe salva o arquivo em Arquivos, abre o app e toca em **Importar repertório**. Ele escolhe entre **substituir** o repertório dele ou **adicionar ao final**.
- O mesmo arquivo serve de **backup**: guarde uma cópia no iCloud Drive. Se você **apagar o ícone** do app, o iPad apaga junto os dados dele.

## 5. Publicar uma versão nova
1. Troque os arquivos no Netlify ou no GitHub.
2. No arquivo `sw.js`, mude `VERSAO` (por exemplo, de `cifra-baixo-v1` para `cifra-baixo-v2`).
3. Abra o app com internet e feche e abra de novo para ele pegar a atualização. Seu repertório não é apagado.
