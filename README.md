# Your space on Build By Us

[Em português](README.pt.md)

Each folder here is a project on the [site](https://buildbyus.github.io). Everything works in the browser, on your phone too.

## Publish in 3 steps

1. **[Edit the project](../../edit/main/my-project/project.json).** Replace the texts with yours and change `"publish": false` to `"publish": true`.
2. **[Write the page](../../edit/main/my-project/page.md).** Say what it is and why you made it.
3. **[Upload a cover](../../upload/main/my-project).** Any image, named `cover.png`.

After each step, tap **Commit changes**. The project shows up on the site within 20 minutes.

**Didn't show up?** Open [Actions](../../actions). If the first line is red, open it to see what to fix.

## When you want more

<details>
<summary><b>Add another project</b></summary>

Create one folder per project, with a `project.json` inside. On GitHub, choose **Add file** and **Create new file**, and type `project-name/project.json`: the slash creates the folder. The folder name goes into the link. If you change it, the old link keeps working and you keep your visits.

</details>

<details>
<summary><b>Everything you can change in project.json</b></summary>

| Field | What it is |
|---|---|
| `publish` | `true` shows the project, `false` hides it |
| `name` | Up to 50 letters. The only required field |
| `description` | One sentence, up to 140 letters |
| `language` | The language you write in, such as `en` or `pt` |
| `tags` | Up to 6 hashtags, without the `#`. Common ones, such as `game`, `web` or `python`, are grouped and translated for you |
| `color` | A colour such as `#1f7a8c`. [Pick one](https://www.google.com/search?q=color+picker) |
| `pattern` | The fabric: `plain`, `stripes`, `dots` or `gingham` |
| `font` | `normal`, `serif`, `rounded` or `mono` |
| `cover` | The file name of the image |
| `links` | Up to 8 buttons, each with `text` and `url`. The first is the main one, such as **Play**: your page shows how many times it was used |
| `repository` | The code on GitHub, as `owner/name`. Also used to count release downloads |
| `part_of` | If it is part of another project of yours, the name of that folder. It shows up on its page |
| `people` | Everyone who helped |

GitHub only counts downloads of files attached to a release.

</details>

<details>
<summary><b>Mention who helped</b></summary>

```json
"people": [
  { "github": "maria", "role": "Art" },
  { "name": "John Smith", "role": "Music", "link": "https://example.com" }
]
```

**Does someone else also want a page for the same project?** They can make it in their own space. If their first button has the same link as yours, both show up together on the site, and you swipe from one to the other. You can make more than one too, such as one about the game and one about the art.

Use `github` for people with an account, or `name` for people without one. `role` and `link` are optional. In `page.md`, write `@maria`. Ask people before you mention them.

</details>

<details>
<summary><b>Headings, images and videos on the page</b></summary>

| You write | You get |
|---|---|
| `## Heading` | A heading |
| `**bold**` and `*italic*` | **bold** and *italic* |
| `- point` | A list |
| `[text](https://...)` | A link |
| `![description](photo.png)` | An image from the same folder |
| A table like this one, with `\|` | A table |
| A YouTube link alone on a line | The video |

Images in a row sit side by side. They can be up to 8 MB: the site shrinks them for you. Other common GitHub formatting works too, but HTML pages and your own code do not.

</details>

<details>
<summary><b>Write in several languages</b></summary>

The site switches to each visitor's language. Your texts can too:

- In `description`, in the `text` of links and in `role`, replace the text with `{ "en": "Play", "pt": "Jogar" }`.
- For the page, create one file per language, such as `page.pt.md` or `page.fr.md`. `page.md` holds your main language.

This is optional. Without it, people who don't understand your language can ask for an automatic translation.

</details>

<details>
<summary><b>Your name and links</b></summary>

In `profile.json` you can add your name, a line about you, and links. The photo is the one on your GitHub account.

</details>
