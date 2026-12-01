# Site de links · Nigel Nunes

## Publicar na Vercel
1. Crie um repositório no GitHub com estes arquivos (ou arraste a pasta em vercel.com/new).
2. Na Vercel: Add New > Project > importe o repositório. Framework: "Other". Sem comando de build.
3. Cada atualização enviada ao GitHub publica o site sozinha.

## Analytics
No projeto da Vercel: aba Analytics > Enable. O script já está na página.

## Endereço www.nigelnunes.com.br
1. Na Vercel: Settings > Domains > adicione `www.nigelnunes.com.br` e também `nigelnunes.com.br`
   (o endereço sem www redireciona para o www).
2. No Registro.br, no domínio nigelnunes.com.br, em DNS > Editar zona, crie os registros que a Vercel mostrar
   (normalmente: CNAME com nome `www` e valor `cname.vercel-dns.com`, e tipo A sem nome apontando para `76.76.21.21`).
   Se já existir outro registro `www` ou um tipo A no domínio, ele precisa ser trocado: o site que estiver lá sai do ar.
3. A atualização do DNS pode levar de alguns minutos a algumas horas.
4. A imagem de prévia no WhatsApp usa https://www.nigelnunes.com.br e só aparece depois que o endereço estiver no ar.

## Atualizar links, textos e fotos
Tudo fica no bloco `const LINKS = {...}` no fim do index.html:
- `whatsapp`: link do WhatsApp do Nigel (botão "Fale comigo" e ícone)
- `redes`: Instagram, YouTube, WhatsApp (rede com url vazia não aparece)
- `projetos`: os banners, na ordem em que aparecem. Cada um tem
  `kicker` (linha pequena), `titulo` (use <br> para quebrar linha), `linha` (texto do rodapé do banner),
  `foto` ou `logo`, e `url`.
- Depois do evento (3/12), apague ou mova o banner do NBA Growth Experience.
- `TEMA`: "preto" ou "azul"

## Trocar uma logo ou foto
Substitua o arquivo em `img/` mantendo o mesmo nome. Logos: PNG transparente. Fotos: até ~300 KB.
