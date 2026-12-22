# Uma carta de amor em retrato

Adaptação vertical 9:16 inspirada no starter **Love Letter Portrait**, de Arpita Gupta (`@arpita_techai`). Um recorte de 760 px da foto, centrado em x=750, é transformado em milhares de pequenas declarações de amor: variações em português e a frase “Eu te amo” em 52 outros idiomas. A parede clara conectada ao topo ou às laterais é removida do retrato formado por palavras; uma transição de cobertura 3×3 suaviza as bordas do cabelo e dos ombros sem modificar a foto original. O contraste tonal das palavras e uma versão em cinza ao fundo ajudam a preservar os detalhes do rosto. O movimento das palavras sob o cursor ou toque é sutil para manter os traços mais estáveis. Após 9 segundos, a cor surge durante 5 segundos. O retrato começa aproximado e se afasta para revelar o enquadramento; toque ou cursor também revelam a cor com saída suave. A roda do mouse ou o gesto de pinça aproximam as palavras, e o arrasto permite explorar a área ampliada. A animação respeita a preferência do aparelho por movimento reduzido. Há modo imersivo para ampliar o retrato.

## Abrir o projeto

1. Extraia esta pasta, se ela estiver em um arquivo ZIP.
2. Abra `index.html` no Chrome ou em outro navegador moderno.
3. A foto enviada já aparece ao abrir. O retrato pode ser ampliado pelo botão **Tela cheia**.

Se o navegador não carregar a foto ao abrir o arquivo diretamente, inicie um servidor local nesta pasta. Com Python instalado, abra o PowerShell aqui e execute:

```powershell
python -m http.server 8000
```

Depois acesse `http://localhost:8000`. Também funciona com a extensão **Live Server** do VS Code.

## Personalizar

- A foto inicial está em `assets/foto-pessoa-amada.jpg` (JPEG com qualidade 90). Para usar outra imagem, substitua esse arquivo mantendo o mesmo nome.
- O texto, densidade das palavras e área de cor estão no início do bloco `<script>` em `index.html`, nas constantes `WORDS`, `FONT_PX`, `LINE` e `HOVER`.
- A foto é servida como arquivo estático junto ao site; o processamento do retrato acontece no navegador.

## Referência e crédito

- Projeto de referência: <https://github.com/Argupta99/creative-code-reels/tree/main/love-letter-portrait>
- Guia de partida: <https://github.com/Argupta99/creative-code-reels/blob/main/love-letter-portrait/Love_Letter_Portrait_Starter_Code.pdf>
- Criadora creditada no projeto de referência: Arpita Gupta, `@arpita_techai`.

Esta é uma adaptação pessoal para a foto enviada nesta conversa. Antes de publicar ou redistribuir uma versão baseada no código de referência, confira as condições de uso e atribuição do repositório original.

## Publicar no GitHub Pages

Coloque `index.html`, `README.md` e a pasta `assets` na raiz de um repositório GitHub. Nas configurações do repositório, abra **Pages**, escolha **Deploy from a branch**, selecione a branch principal e a pasta `/ (root)`, e salve. O GitHub mostrará o endereço público do site nessa mesma tela. Como a foto acompanha o site, qualquer pessoa que tenha acesso ao endereço poderá vê-la.

