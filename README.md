# O teu espaço no Build By Us

Cada pasta deste repositório é um projeto no [site](https://buildbyus.github.io). Podes fazer tudo no site do GitHub, também no telemóvel.

## Publicar o primeiro projeto

1. Abre a pasta `o-meu-projeto`, depois o `projeto.json`, e carrega no lápis para editar.
2. Troca os textos pelos teus e muda `"publicar": false` para `"publicar": true`.
3. Carrega em **Commit changes**.
4. Para mudar a capa, volta à pasta, escolhe **Add file** e **Upload files**, e envia a tua imagem com o nome `capa.png`.
5. Edita o `pagina.md` com o texto da página.

O projeto aparece no site em 10 a 15 minutos.

**Correu mal?** Abre o separador **Actions**. Se a última linha estiver a vermelho, entra nela para veres o que corrigir.

## Mais projetos

Cria uma pasta por projeto, com um `projeto.json` lá dentro. No GitHub, em **Add file** e **Create new file**, escreve `nome-do-projeto/projeto.json`: a barra cria a pasta. O nome da pasta fica no link, por isso evita mudá-lo depois.

## O projeto.json

| Campo | O que é |
|---|---|
| `publicar` | `true` mostra o projeto, `false` esconde-o |
| `nome` | Até 50 letras. É o único obrigatório |
| `descricao` | Uma frase, até 140 letras |
| `tags` | Até 6 hashtags, sem o `#` |
| `cor` | Uma cor como `#1f7a8c`. [Escolher uma](https://www.google.com/search?q=color+picker) |
| `padrao` | O tecido: `liso`, `riscas`, `bolinhas` ou `xadrez` |
| `letra` | `normal`, `serifa`, `redonda` ou `maquina` |
| `capa` | O nome do ficheiro da imagem |
| `links` | Até 8 botões, cada um com `texto` e `url` |
| `repositorio` | O código no GitHub, como `dono/nome`. Também serve para contar os downloads das releases |
| `pessoas` | Todas as que ajudaram |

O GitHub só conta downloads de ficheiros anexados a uma release.

## Mencionar pessoas

```json
"pessoas": [
  { "github": "maria", "papel": "Arte" },
  { "nome": "João Silva", "papel": "Música", "link": "https://exemplo.pt" }
]
```

Usa `github` para quem tem conta, ou `nome` para quem não tem. O `papel` e o `link` são opcionais. No `pagina.md`, escreve `@maria`. Pergunta às pessoas antes de as mencionares.

## O pagina.md

| Escreves | Aparece |
|---|---|
| `## Título` | Um título |
| `**negrito**` e `*itálico*` | **negrito** e *itálico* |
| `- ponto` | Uma lista |
| `[texto](https://...)` | Um link |
| `![descrição](foto.png)` | Uma imagem da mesma pasta |
| Um link do YouTube sozinho numa linha | O vídeo |

Imagens seguidas ficam lado a lado. Podem ter até 8 MB: o site reduz o tamanho sozinho. HTML e código próprio não funcionam.

## O teu perfil

No `perfil.json` podes pôr o teu nome, uma frase sobre ti e links. A fotografia é a da tua conta do GitHub.
