# Uma carta de amor em retrato

Adaptação vertical 9:16 inspirada no starter **Love Letter Portrait**, de Arpita Gupta (`@arpita_techai`). A foto é enquadrada de perto e transformada em milhares de pequenas declarações de amor, com variações em português e equivalentes em outros idiomas. A parede clara ligada à borda superior é escurecida para destacar o rosto. A abertura começa aproximada e se afasta até revelar o retrato; ao passar o cursor ou tocar na imagem, as palavras revelam a cor original. Há também um modo imersivo para ampliar o retrato dentro da página. O PNG salvo tem 1080 × 1920 pixels.

## Abrir o projeto

1. Extraia esta pasta, se ela estiver em um arquivo ZIP.
2. Abra `index.html` no Chrome ou em outro navegador moderno.
3. A foto enviada já aparece ao abrir. Use **Trocar foto** para escolher outra e **Salvar imagem PNG** para guardar o retrato.

Se o navegador não carregar a foto ao abrir o arquivo diretamente, inicie um servidor local nesta pasta. Com Python instalado, abra o PowerShell aqui e execute:

```powershell
python -m http.server 8000
```

Depois acesse `http://localhost:8000`. Também funciona com a extensão **Live Server** do VS Code.

## Personalizar

- A foto inicial está em `assets/foto-pessoa-amada.png`. Substitua esse arquivo por outra imagem PNG com o mesmo nome ou escolha a foto pelo botão.
- O texto, densidade das palavras e área de cor estão no início do bloco `<script>` em `index.html`, nas constantes `WORDS`, `FONT_PX`, `LINE` e `HOVER`.
- O processamento acontece no navegador. A imagem não é enviada a um servidor.

## Referência e crédito

- Projeto de referência: <https://github.com/Argupta99/creative-code-reels/tree/main/love-letter-portrait>
- Guia de partida: <https://github.com/Argupta99/creative-code-reels/blob/main/love-letter-portrait/Love_Letter_Portrait_Starter_Code.pdf>
- Criadora creditada no projeto de referência: Arpita Gupta, `@arpita_techai`.

Esta é uma adaptação pessoal para a foto enviada nesta conversa. Antes de publicar ou redistribuir uma versão baseada no código de referência, confira as condições de uso e atribuição do repositório original.

## Publicar no GitHub Pages

Coloque `index.html`, `README.md` e a pasta `assets` na raiz de um repositório GitHub. Nas configurações do repositório, abra **Pages**, escolha **Deploy from a branch**, selecione a branch principal e a pasta `/ (root)`, e salve. O GitHub mostrará o endereço público do site nessa mesma tela. Como a foto acompanha o site, qualquer pessoa que tenha acesso ao endereço poderá vê-la.

