# O teu espaço no Build By Us

[English](README.md)

Cada pasta deste repositório é um projeto no [site](https://buildbyus.github.io). Podes fazer tudo no site do GitHub, também no telemóvel.

## Publicar o primeiro projeto

1. Abre a pasta `my-project`, depois o `project.json`, e carrega no lápis para editar.
2. Troca os textos pelos teus e muda `"publish": false` para `"publish": true`.
3. Carrega em **Commit changes**.
4. Para mudar a capa, volta à pasta, escolhe **Add file** e **Upload files**, e envia a tua imagem com o nome `cover.png`.
5. Edita o `page.md` com o texto da página.

O projeto aparece no site em menos de 20 minutos.

**Correu mal?** Abre o separador **Actions**. Se a última linha estiver a vermelho, entra nela para veres o que corrigir.

## Mais projetos

Cria uma pasta por projeto, com um `project.json` lá dentro. No GitHub, em **Add file** e **Create new file**, escreve `nome-do-projeto/project.json`: a barra cria a pasta. O nome da pasta fica no link, por isso evita mudá-lo depois.

## O project.json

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
| `people` | Todas as que ajudaram |

O GitHub só conta downloads de ficheiros anexados a uma release.

## Mencionar pessoas

```json
"people": [
  { "github": "maria", "role": "Arte" },
  { "name": "João Silva", "role": "Música", "link": "https://exemplo.pt" }
]
```

Usa `github` para quem tem conta, ou `name` para quem não tem. O `role` e o `link` são opcionais. No `page.md`, escreve `@maria`. Pergunta às pessoas antes de as mencionares.

## O page.md

| Escreves | Aparece |
|---|---|
| `## Título` | Um título |
| `**negrito**` e `*itálico*` | **negrito** e *itálico* |
| `- ponto` | Uma lista |
| `[texto](https://...)` | Um link |
| `![descrição](foto.png)` | Uma imagem da mesma pasta |
| Um link do YouTube sozinho numa linha | O vídeo |

Imagens seguidas ficam lado a lado. Podem ter até 8 MB: o site reduz o tamanho sozinho. HTML e código próprio não funcionam.

## Outras línguas

O site muda para a língua de quem visita. Os teus textos também podem mudar:

- Na `description`, no `text` dos links e no `role`, troca o texto por `{ "pt": "Jogar", "en": "Play" }`.
- Para a página, cria um ficheiro por língua, como `page.en.md` ou `page.fr.md`. O `page.md` fica com a tua língua.

É opcional. Sem isto, quem não entender a tua língua pode pedir a tradução automática.

## O teu perfil

No `profile.json` podes pôr o teu nome, uma frase sobre ti e links. A fotografia é a da tua conta do GitHub.
