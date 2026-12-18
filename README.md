# Cervejarte

Fonte do site estático que recria o antigo **Blog Cervejarte**, de Ricardo Rosa,
publicado em **<https://cervejarte.org/blog/>** via GitHub Pages.

O blog, sobre produção artesanal de cerveja, esteve ativo de 2007 a 2014 e ficou
no ar até por volta de 2020, junto com a página **Calcularte**, de calculadoras
para cervejeiros. Este repositório o republica como um arquivo somente leitura,
preservando os endereços originais (`cervejarte.org/blog/AAAA/MM/DD/titulo-do-post/`),
as categorias, as páginas, as calculadoras e os comentários aprovados. Os
comentários estão encerrados, e e-mails e IPs de quem comentou foram removidos.

## Conteúdo

| Caminho | O que é |
|---|---|
| `blog/` | o blog gerado (páginas HTML, imagens, feed RSS) |
| `tools/` | os scripts que geram `blog/` a partir do backup do WordPress, o tema e os posts novos — veja [`tools/README.md`](tools/README.md) |
| `index.html` | página provisória que redireciona para `/blog/`, até o site principal da Cervejarte voltar |
| `404.html`, `CNAME`, `.nojekyll` | configuração do GitHub Pages para o domínio `cervejarte.org` |

O backup original do WordPress (dump SQL e `wp-content`) não faz parte deste
repositório.

## In English

Source of the static site that recreates Ricardo Rosa's old Cervejarte homebrewing
blog (2007–2014), served at <https://cervejarte.org/blog/> by GitHub Pages. It is a
read-only archive built from the WordPress backup by the scripts in `tools/`,
keeping the original permalinks, categories, calculators and approved comments,
with commenters' e-mail addresses and IPs removed.
