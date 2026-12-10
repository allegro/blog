# Agent instructions

This repository contains [Allegro](https://allegro.tech)’s public-facing technology blog, built with Jekyll.
These instructions and the linked guides and skills apply to any coding-agent harness working in this repository.

## Load the guidance for your task

Before starting a task, load the required skills and read the required guides below. Load additional guidance only when its task becomes relevant.
If your harness cannot load skills, read their `SKILL.md` files directly and follow them.
Paths in this table are relative to the repository root; links within each guide or skill are relative to that file.

| Task | Required guidance |
| --- | --- |
| Write, edit, or review blog content | [Blog-post rules](.agents/guides/blog-posts.md) and relevant sections of [CONTRIBUTING.md](CONTRIBUTING.md) |
| Check a post or review a pull request containing posts | Also load [review-blog-post](.agents/skills/review-blog-post/SKILL.md) |
| Write or suggest social media posts | [social-media](.agents/skills/social-media/SKILL.md) |
| Prepare a post for publication | [prepare-publication](.agents/skills/prepare-publication/SKILL.md); follow its scoped sequence and load other guidance when it directs you to |
| Build, preview, or change site features | [Development](.agents/guides/development.md) |

Apply the relevant rules in [CONTRIBUTING.md](CONTRIBUTING.md) to your task.
Publication preparation alone does not request an editorial review: perform only the actions specified in its skill unless the user asks for more.
When reviewing a pull request, apply the shared review skill to every modified `_posts/*.md` file.

## Project map

- `_posts/`: blog posts, named `yyyy-MM-dd-title.md`.
- `assets/img/articles/`: post-specific image directories, normally matching the post’s filename without `.md`.
- `_data/members.yml`: author names, bios, roles, and optional social profiles.
- `assets/img/authors/` and `authors/`: author JPEG portraits and author pages.
- `_layouts/` and `_includes/`: Jekyll layouts and reusable templates.
- `about/index.html`: the About page.
- `_config.yml`: site configuration, plugins, and URL defaults.
- `.github/workflows/`: build, deployment, and publication workflows.
- `scripts/prepare_publication/`: publication-preparation script and historical generation prompts.
- `.agents/guides/`: shared blog-post rules and development guidance.
- `.agents/skills/`: project-local skills for post reviews, publication preparation, and social media drafts.

## Further context

- [README.md](README.md): project goals, editorial team, and contact information.
- [CONTRIBUTING.md](CONTRIBUTING.md): author setup, editorial process, and local dependency installation.
- [.editorconfig](.editorconfig): source-file formatting settings.
