---
name: prepare-publication
description: >-
  Prepare a blog post for publication by updating its date and asset paths, building the site, and suggesting social media posts.
  Use when asked to prepare a post for publication; this does not request an editorial review.
---

# Preparing a blog post for publication

When asked to prepare a post for publication, perform the following actions and only these actions, including smaller steps necessary to achieve them.
Do not run other checks or modifications unless explicitly told to. In particular, publication preparation alone does not request an editorial review.

1. Make sure you are working on a single blog post provided in your context. If it is unclear which post to use, suggest the latest post by date.
2. From the repository root, run `python3 scripts/prepare_publication/prepare_publication.py <path-to-post>` with the post as the argument.
   - The script uses today’s local date, renames the tracked post and image directory with `git mv`, and updates matching asset paths within the post.
   - It finds the image directory by the post’s old date, using the slug to disambiguate multiple matches. If none exists, image updates are skipped.
   - Stop if the script ends with an error. Earlier steps may already have changed files when an error occurs.
3. Run `bundle exec jekyll build`. If it fails, print the error message and stop all further actions.
4. Ask whether the user wants to view the rendered post after the modification. Print the question with a large, well-visible font.
   - If they confirm, read the local-server guidance in [Development](../../guides/development.md#local-server), then run `bundle exec jekyll serve --detach`.
   - Capture the base URL printed before the command finishes, and tell the user where to view the post.
   - The default post URL path is `/yyyy/MM/slug.html`, where `slug` comes from the filename, not the front-matter title. Check for front-matter URL overrides.
5. Load the [social-media skill](../social-media/SKILL.md) and suggest social media posts for the blog post.
