# Blog-post rules

Read this guide before writing, editing, or reviewing blog content. Also apply relevant rules in
[CONTRIBUTING.md](../../CONTRIBUTING.md).

## Audience and scope

- Posts are published on the blog of Allegro, a high-tech company based in Poland. If the post mentions Allegro, the first
  use of the name should be the link `[Allegro](https://allegro.tech)`.
- Posts are intended for technical audiences, such as software engineers, testers, and UI designers. Each reader may specialize in a different area,
  but general technical knowledge is expected.
- The audience is international and may not be familiar with Allegro or Polish culture. Explain references to Allegro or other entities well known
  in Poland but not abroad.

## Post and author files

- Blog posts are separate Markdown files in `_posts/`, named `yyyy-MM-dd-title.md`. The date is the publication date (or a provisional date before
  publication), and `title` is a slug: a short, hyphen-separated version of the post title.
- Images used in a post should be stored in `assets/img/articles/yyyy-MM-dd-title/`, matching the post’s filename without `.md`.
- Add each author to [_data/members.yml](../../_data/members.yml) with their identifier (usually `firstname.lastname`), full name, a short bio,
  and optional social profile links.
- Add a JPEG portrait to `assets/img/authors/`, named after the author’s identifier followed by `.jpg` (usually `firstname.lastname.jpg`).
  The templates hard-code this extension.
- Create `authors/firstname.lastname/index.md`, using the author’s identifier and this template:

  ```yaml
  ---
  layout: author
  author: firstname.lastname
  ---
  ```

## Language

- Write posts in English. Use either American or British English consistently within a post. Prefer American English when in doubt.
- Use typographic quotes `“”` and `‘’`, typographic apostrophes `’`, and em dashes (`—`) where appropriate, surrounded by spaces on both sides.
  These typography rules apply to prose, not code snippets.
- Keep language clear and concise while allowing each author their own style.

## Formatting

- Follow `max_line_length` in [.editorconfig](../../.editorconfig), except for lines containing long URLs, tables, or code blocks.
- Use Markdown syntax for images without captions. For images with captions, use:

  ```html
  <figure>
  <img alt="Alt text" src="/assets/img/articles/yyyy-MM-dd-title/short-image-name.jpg" />
  <figcaption>
  Image caption, usually the same as alt text
  </figcaption>
  </figure>
  ```

- Do not precede the first paragraph with a heading.
- Start headings at level 2.
- Link to other blog posts using relative links with the syntax `[Link text]({% post_url YYYY-MM-dd-title-slug %})`.

## Confidentiality

- Posts may not reveal confidential information about Allegro or its customers. Examples include:
  - Financial information that has not been officially released by the company.
  - Confidential details of internal processes and tools, or unannounced business plans. Discussing the technologies we use is allowed.
  - Technical information that allows readers to infer confidential information. For example, request counts may be confidential if they reveal sales volume.
- Approximate, order-of-magnitude scale figures are usually acceptable; follow [CONTRIBUTING.md](../../CONTRIBUTING.md#review-guidelines)
  and consult the IT Security Team when in doubt.
- If potentially confidential information appears, print a clear warning that it may not be suitable for publication. Advise the author to ask for help
  on the #allegro-tech-blog Slack channel and consult the IT Security Team.

## Images

Apply these rules to image contents, alt text, and captions:

- Explicitly ask the author whether they have permission to use all images. Images must be the author’s own work, used with explicit permission,
  in the public domain, or under a license allowing free use. Ensure proper attribution where required.
- Analyze image contents. If an image contains individual faces, except as small parts of a larger crowd, explicitly ask whether the author has permission
  to publish them. Suggest blurring faces if permission is absent.
- Warn if a diagram or line drawing has a transparent background that could make it hard to understand in dark mode.
