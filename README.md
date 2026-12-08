# Site do RTN Lab (rtnlab.com)

Landing page estática: um único `index.html` (HTML, CSS e JS sem dependências, só a fonte do Google Fonts).

## Antes de publicar
No fim do `index.html`, preencha o bloco `CONFIG`:
- `whatsapp`: número com DDI e DDD, só dígitos (ex.: 5511999999999). O formulário abre o WhatsApp com a mensagem pronta.
- `email`: usado se não houver WhatsApp, e mostrado como canal de contato.
- `instagram`: opcional.

Os textos das ferramentas ficam no array `TOOLS`, no mesmo arquivo.

## Links diretos
Cada ferramenta abre por âncora: `rtnlab.com/#recibos`, `#clinica`, `#vendas`.

## Hospedagem
Qualquer host estático serve: Vercel, Netlify, Cloudflare Pages, GitHub Pages ou a pasta pública da hospedagem atual. Basta enviar o `index.html` para a raiz do domínio.
