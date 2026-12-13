# Studio Website Content

This Repository contains the cms content for the [studiomuehlberger.com](https://studiomuehlberger.com) website

## Structure

Every page is one folder: `{collection}/{slug}/{slug}.mdx`, with its images in `{collection}/{slug}/images/` (referenced as `/images/foo.webp` or `images/foo.webp`).

| Collection  | Route               | Sorted by          |
| ----------- | ------------------- | ------------------ |
| `projects/` | `/projects/{slug}`  | `date`, newest first |
| `services/` | `/services/{slug}`  | `order`            |
| `legal/`    | `/legal/{slug}`     | `order`            |

Frontmatter: `title`, `type` (first hero line), `visibility` (`public`/`private`), optional `previewImage`, `details1`, `details2`, `date`, `scope`, `order`, `metaTitle` (browser tab title), `description`.

A `<ContentSection title="…" id="…">` with an `id` gets an entry in the page's table of contents (a leading "1. " in the title is dropped there).
