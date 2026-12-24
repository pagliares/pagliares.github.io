# pagliares.github.io

Site pessoal de Rodrigo Martins Pagliares, publicado em <https://pagliares.github.io/>.

O site é feito em [Quarto](https://quarto.org). Para ver as mudanças no computador, rode `quarto preview`.

- `index.qmd`, `disciplinas.qmd`, `pesquisa.qmd`, `sobre.qmd` e `contato.qmd`: páginas do menu.
- `_cartoes-disciplinas.qmd`: cartões das disciplinas, usados no início e na página Disciplinas. Edite só aqui.
- `_cartoes-cursos.qmd`: cartões dos cursos, usados nas mesmas duas páginas. Para incluir um curso, copie um bloco `::: {.cartao}`.
- `_quarto.yml`: menu, rodapé e temas claro e escuro.
- `recursos/`: estilos, fotos e fundos.

Cada pull request aceito na `main` publica o site automaticamente (`.github/workflows/publicar.yml`). Em **Settings > Pages**, a opção **Source** precisa estar em **GitHub Actions**.

Os sites das disciplinas e dos cursos ficam em `https://pagliares.github.io/<nome-do-repositório>/`. Não crie aqui pastas ou páginas com esses nomes, para não haver conflito de endereço.
