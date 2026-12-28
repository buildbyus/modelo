# O teu espaço no Build By Us

[In English](README.md)

Cada pasta daqui é um projeto no [site](https://buildbyus.github.io). Faz-se tudo no browser, também no telemóvel.

## Publicar em 3 passos

1. **[Edita o projeto](../../edit/main/my-project/project.json).** Troca os textos pelos teus e muda `"publish": false` para `"publish": true`.
2. **[Escreve a página](../../edit/main/my-project/page.md).** Diz o que é e porque o fizeste.
3. **[Envia uma capa](../../upload/main/my-project).** Qualquer imagem, com o nome `cover.png`.

No fim de cada passo, carrega em **Commit changes**. O projeto aparece no site em menos de 20 minutos.

**Não apareceu?** Abre as [Actions](../../actions). Se a primeira linha estiver a vermelho, entra nela para veres o que corrigir.

## Quando quiseres mais

<details>
<summary><b>Juntar outro projeto</b></summary>

Cria uma pasta por projeto, com um `project.json` lá dentro. No GitHub, em **Add file** e **Create new file**, escreve `nome-do-projeto/project.json`: a barra cria a pasta. O nome da pasta fica no link. Se o mudares, o link antigo continua a funcionar e não perdes as visitas.

</details>

<details>
<summary><b>Tudo o que podes mudar no project.json</b></summary>

| Campo | O que é |
|---|---|
| `publish` | `true` mostra o projeto, `false` esconde-o |
| `name` | Até 50 letras. É o único obrigatório |
| `description` | Uma frase, até 140 letras |
| `language` | A língua em que escreves, como `pt` ou `en` |
| `tags` | Até 6 hashtags, sem o `#`. As mais comuns, como `jogo`, `web` ou `python`, são arrumadas por grupos e traduzidas sozinhas |
| `color` | Uma cor como `#1f7a8c`. [Escolher uma](https://www.google.com/search?q=color+picker) |
| `pattern` | O tecido: `plain`, `stripes`, `dots` ou `gingham` |
| `font` | `normal`, `serif`, `rounded` ou `mono` |
| `cover` | O nome do ficheiro da imagem |
| `links` | Até 8 botões, cada um com `text` e `url`. O primeiro é o principal, como **Jogar**: a tua página mostra quantas vezes foi usado |
| `repository` | O código no GitHub, como `dono/nome`. Também serve para contar os downloads das releases |
| `part_of` | Se faz parte de outro projeto teu, o nome dessa pasta. Aparece na página dele |
| `people` | Todas as que ajudaram |

O GitHub só conta downloads de ficheiros anexados a uma release.

</details>

<details>
<summary><b>Mencionar quem ajudou</b></summary>

```json
"people": [
  { "github": "maria", "role": "Arte" },
  { "name": "João Silva", "role": "Música", "link": "https://exemplo.pt" }
]
```

**A outra pessoa também quer uma página do mesmo projeto?** Pode fazê-la no espaço dela. Se o primeiro botão tiver o mesmo link que o teu, as duas aparecem juntas no site, e passa-se de uma para a outra a deslizar. Tu também podes fazer mais do que uma, por exemplo uma sobre o jogo e outra sobre os desenhos.

Usa `github` para quem tem conta, ou `name` para quem não tem. O `role` e o `link` são opcionais. No `page.md`, escreve `@maria`. Pergunta às pessoas antes de as mencionares.

</details>

<details>
<summary><b>Títulos, imagens e vídeos na página</b></summary>

| Escreves | Aparece |
|---|---|
| `## Título` | Um título |
| `**negrito**` e `*itálico*` | **negrito** e *itálico* |
| `- ponto` | Uma lista |
| `[texto](https://...)` | Um link |
| `![descrição](foto.png)` | Uma imagem da mesma pasta |
| Uma tabela como esta, com `\|` | Uma tabela |
| Um link do YouTube sozinho numa linha | O vídeo |

Imagens seguidas ficam lado a lado. Podem ter até 8 MB: o site reduz o tamanho sozinho. O resto da formatação habitual do GitHub também funciona, mas páginas HTML e código próprio não.

</details>

<details>
<summary><b>Escrever em várias línguas</b></summary>

O site muda para a língua de quem visita. Os teus textos também podem mudar:

- Na `description`, no `text` dos links e no `role`, troca o texto por `{ "pt": "Jogar", "en": "Play" }`.
- Para a página, cria um ficheiro por língua, como `page.en.md` ou `page.fr.md`. O `page.md` fica com a tua língua.

É opcional. Sem isto, quem não entender a tua língua pode pedir a tradução automática.

</details>

<details>
<summary><b>O teu nome e links</b></summary>

No `profile.json` podes pôr o teu nome, uma frase sobre ti e links. A fotografia é a da tua conta do GitHub.

</details>
