# Writing pages

seemore renders GitHub Flavoured Markdown in `.md` and `.mdx` files, plus the additions below. Read this before writing anything beyond prose.

Page settings (`title`, `description`, `icon`, `order`, `draft`) go in the frontmatter: see the table in `scaffolding.md`. `icon` takes a [Lucide](https://lucide.dev) icon name, such as `BookOpen`.

## Page addresses

| File | Address |
| --- | --- |
| `index.md` | `/` |
| `README.md` (root) | `/` |
| `getting-started.md` | `/getting-started` |
| `guide/index.md` | `/guide` |
| `guide/Deep Dive.md` | `/guide/deep-dive` |

Both `/guide` and `/guide/` work on every host. In one directory `index.md` wins over `README.md`, with a warning naming the file it ignored. Two files slugifying to the same address is a build error naming both.

## Linking between pages

Prefer `[[wikilinks]]`:

```md
See [[getting-started]], or [[guide/writing|how to write pages]], or [[configuration#Search]].
```

They take a page name, not a relative path, so they survive a file moving. Relative `.md` links also work and resolve automatically, so existing content doesn't need converting.

Dead links are a warning in the preview and in the build, listed at the end of the build output. The build still succeeds, so check that list rather than relying on a failure.

## Admonitions

```md
> [!NOTE]
> Worth knowing.

> [!TIP]
> A better way to do it.

> [!WARNING]
> This will surprise you.
```

In `.mdx`, `<Callout type="warn" title="Careful">…</Callout>` is the same box with an explicit title. `type` is `info`, `warn`, `error`, `success` or `idea`.

## Steps

Numbered headings become a drawn, numbered sequence, rule and markers added for you:

```md
## 1. Install it

## 2. Point it at a folder
```

Use for anything procedural — reads far better than a bare ordered list.

## Code blocks

Highlighted at build time by Shiki, in the theme's colours. Settings go on the fence line, after the language:

````md
```ts title="server.ts" lineNumbers
const port = 4040;
```
````

| On the fence | Effect |
| --- | --- |
| `title="server.ts"` | Filename bar above the block |
| `lineNumbers` | Numbers down the side; `lineNumbers=5` starts at 5 |
| `noCopy` | No copy button on this one block |

Line markers are comments in the code's own comment syntax, and never reach the page:

```ts
const marked = 1; // [!code highlight]
const added = 2; // [!code ++]
const removed = 3; // [!code --]
const focused = 4; // [!code focus]
const found = 'needle'; // [!code word:needle]
```

So `# [!code highlight]` in Python, `<!-- [!code highlight] -->` in HTML.

## Diagrams

Mermaid and D2, straight from a fence, no setup, rendered in the browser:

````md
```mermaid
flowchart LR
  A[Markdown] --> B[seemore] --> C[Site]
```
````

````md
```d2
markdown -> seemore -> site
```
````

Reach for one when the content is genuinely a graph or sequence — three boxes in a row is worse than the sentence it replaces.

## Images, PDFs, video and audio

Drop the file next to the page and link it relatively. Images are inlined as hashed assets with click-to-zoom; PDFs open in the browser's own viewer.

```md
![The dashboard, with the filters panel open](./dashboard.png)

[The spec](./spec.pdf)
```

Always write real alt text describing what's in the image — it's what a screen reader and a search index get.

Video and audio use the HTML tag, in `.md` or `.mdx`. A relative `src` (and a video's `poster`) on `<video>`, `<audio>`, `<source>` or `<track>` is bundled the same way as an image; a remote `https://` URL is left as written.

```html
<video controls width="100%">
  <source src="./demo.webm" type="video/webm">
  <source src="./demo.mp4" type="video/mp4">
</video>
```

List a WebM source before the MP4. VS Code's preview, including seemore's own extension panel, cannot decode H.264, so an MP4-only video sits at 0:00 there while it plays in a browser. `ffmpeg -i demo.mp4 -c:v libvpx-vp9 -crf 32 -b:v 0 -c:a libopus demo.webm` makes one. `![](./demo.mp4)` does not render a player; use the tag.

## Components

An `.mdx` file can use these without importing anything. Any other component must be defined in the page or imported (see Custom components below), or the build fails, naming the file and the component. fumadocs' `<Tabs>`, `<Accordions>` and `<Files>` are not built in.

| Component | What it is |
| --- | --- |
| `<Callout type="warn" title="…">` | The box `> [!WARNING]` produces |
| `<Card>`, `<Cards>` | The link cards the generated index is built from |
| `<CodeBlockTabs>` | One code block per tab: npm, pnpm, yarn, bun |
| `<Mermaid>`, `<D2>` | What a diagram fence compiles to; usable directly |
| `<Pdf>` | The viewer a linked PDF opens in |
| `<Term tip="…" image="…">` | A word with a hint that opens on hover, tap or keyboard focus |

In a plain `.md` file a tag is HTML, not JSX: `<Callout>` renders as an unknown element with its text inside, not as the component. So components need the `.mdx` extension — if a user's `<Callout>` "isn't working", check the extension first.

A term goes inline, inside a sentence. Give it a `tip`, an `image`, or both:

```mdx
Set the page title in the <Term tip="The YAML block between two --- lines at the top of a Markdown file.">frontmatter</Term>.
```

`tip` is plain text: Markdown and links inside it show literally. `image` is a sibling file, resolved like any other image. `<Term>` needs seemore 2.3.0 or newer.

Code tabs need a `defaultValue`, or the block opens with nothing selected. Leave a blank line around each fence:

````mdx
<CodeBlockTabs defaultValue="npm">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="npm">npm</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="pnpm">pnpm</CodeBlockTabsTrigger>
  </CodeBlockTabsList>
  <CodeBlockTab value="npm">

```bash
npm i seemore
```

  </CodeBlockTab>
  <CodeBlockTab value="pnpm">

```bash
pnpm add seemore
```

  </CodeBlockTab>
</CodeBlockTabs>
````

### Custom components

Try Markdown and the built-in components first. Write your own when the page needs something they can't do, such as filtering a long list or a custom layout.

Define it in the page with `export`, and import hooks from `react`:

```mdx
import { useState } from "react";

# Reading list

<BookFilter />

export const books = [
  { title: "Dune", read: true },
  { title: "Emma", read: false },
];

export const BookFilter = () => {
  const [unreadOnly, setUnreadOnly] = useState(false);
  return (
    <div style={{ padding: "16px", border: "1px solid var(--color-fd-border)", borderRadius: "12px", background: "var(--color-fd-card)" }}>
      <button type="button" onClick={() => setUnreadOnly(!unreadOnly)}>{unreadOnly ? "Show all" : "Unread only"}</button>
      {books.filter((b) => !unreadOnly || !b.read).map((b) => <p key={b.title}>{b.title}</p>)}
    </div>
  );
};
```

Or keep it in a file next to the page, for a long component or one that several pages use. `.jsx`, `.tsx` and `.json` files all import by relative path:

```mdx
import { BookFilter } from "./book-filter.tsx";
import books from "./books.json";

<BookFilter books={books} />
```

- **Search doesn't see generated text.** Text that comes from a variable, a data file or inside a component is on the page but not in the search index. Put text people will search for in the page itself, or pass it between the tags: `<Box>This is indexed.</Box>`.
- **Built-in components don't work inside your component's code.** `<Callout>` there fails with `Callout is not defined`. Pass it in from the page instead: `<Panel><Callout>…</Callout></Panel>`, with `Panel` rendering `children`.
- **Interactivity is lost in `seemore export`.** The single HTML file keeps what the component first renders, but its buttons and state do nothing. They work in the preview and the built site.
- **Put lists and headings between tags on their own lines.** `<Box>- item</Box>` shows the dash literally. Inline Markdown such as `**bold**` works on the same line as the tag.
- **Style with inline `style`**, or with the `css` option in the config. Don't count on Tailwind classes: one that seemore doesn't already use has no CSS behind it.
- **Use the theme's colours**, so the component follows light, dark and any preset: `--color-fd-background`, `--color-fd-foreground`, `--color-fd-card`, `--color-fd-border`, `--color-fd-muted`, `--color-fd-muted-foreground`, `--color-fd-primary`, `--color-fd-primary-foreground`, `--color-fd-accent`, `--color-fd-success`, `--color-fd-warning`, `--color-fd-error`, `--color-fd-info`.
- **Rely on `react` only.** Importing a package such as `lucide-react` fails the build unless it is installed in the user's project; don't install one without asking. `fumadocs-ui` happens to resolve because seemore uses it internally, which a seemore update can change.

## Editing someone else's content

Two rules — getting these wrong is how you lose a user's trust:

- **Change what was asked and nothing else.** Don't reflow paragraphs, re-wrap lines, normalise quotes or "tidy" headings in a file you were asked to fix one sentence in. The diff should be readable.
- **Keep their voice.** If their docs are terse and lowercase, write terse and lowercase.

When restructuring is genuinely needed (splitting a 3,000-line file), describe the split and get a yes before moving text.

## A style that suits docs

- Lead with what the reader wants to do; put background after, or leave it out.
- One idea per section, with a heading that says what the section is about.
- Show the command or code, then explain it — a reader scanning for the snippet should find it without reading the prose.
- Prefer a table over a bulleted list of key–value pairs.
- Write the page someone would want at the moment they're stuck.
