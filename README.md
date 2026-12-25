# Your space on Build By Us

[Português](README.pt.md)

Each folder in this repository is a project on the [site](https://buildbyus.github.io). You can do everything on the GitHub website, on your phone too.

## Publish your first project

1. Open the `my-project` folder, then `project.json`, and tap the pencil to edit it.
2. Replace the texts with yours and change `"publish": false` to `"publish": true`.
3. Tap **Commit changes**.
4. To change the cover, go back to the folder, choose **Add file** and **Upload files**, and upload your image with the name `cover.png`.
5. Edit `page.md` with the text of your page.

The project shows up on the site within 20 minutes.

**Something wrong?** Open the **Actions** tab. If the first line is red, open it to see what to fix.

## More projects

Create one folder per project, with a `project.json` inside. On GitHub, choose **Add file** and **Create new file**, and type `project-name/project.json`: the slash creates the folder. The folder name goes into the link, so avoid changing it later.

## project.json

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
| `people` | Everyone who helped |

GitHub only counts downloads of files attached to a release.

## Mention people

```json
"people": [
  { "github": "maria", "role": "Art" },
  { "name": "John Smith", "role": "Music", "link": "https://example.com" }
]
```

Use `github` for people with an account, or `name` for people without one. `role` and `link` are optional. In `page.md`, write `@maria`. Ask people before you mention them.

## page.md

| You write | You get |
|---|---|
| `## Heading` | A heading |
| `**bold**` and `*italic*` | **bold** and *italic* |
| `- point` | A list |
| `[text](https://...)` | A link |
| `![description](photo.png)` | An image from the same folder |
| A YouTube link alone on a line | The video |

Images in a row sit side by side. They can be up to 8 MB: the site shrinks them for you. HTML and your own code do not work.

## Other languages

The site switches to each visitor's language. Your texts can too:

- In `description`, in the `text` of links and in `role`, replace the text with `{ "en": "Play", "pt": "Jogar" }`.
- For the page, create one file per language, such as `page.pt.md` or `page.fr.md`. `page.md` holds your main language.

This is optional. Without it, people who don't understand your language can ask for an automatic translation.

## Your profile

In `profile.json` you can add your name, a line about you, and links. The photo is the one on your GitHub account.
