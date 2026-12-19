# simpleshapes

## Running dev

- [Hugo quick start](https://gohugo.io/getting-started/quick-start/)
- `hugo server -D`

## Design

The theme follows the "Riso × Ledger" redesign: paper and ink with the three
logo shapes (pink triangle, green square, yellow circle) printed in grainy
colour. It switches to a dark palette automatically when the reader's system
is in dark mode.

## Home page

The home page text lives in the front matter of `content/_index.md`:
`kicker`, `headline`, `lede`, `facts` (label, value, optional url) and `about`.
The body of that file is the rest of the About section.

## Articles

- The page header shows the title, date, reading time, tags and byline, so a
  leading `# Heading` that repeats the title is hidden automatically.
- Articles with three or more `##` headings get a numbered contents list, and
  each `##` heading gets a numbered coloured circle.
- Add `pullquote: "..."` to an article's front matter to show that line under
  its title in article lists and in "Read next".

## Pull quotes

Use a Markdown blockquote in an article to get a full-width pink band with
large italic text:

```markdown
> A little debt speeds development so long as it is paid back promptly with a rewrite.
```

For multiple paragraphs, separate them with a line containing only `>`.
The older `<div class="quote">` markup still works for an inline quote with a
pink rule.
