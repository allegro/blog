# Development

Read the relevant sections of [CONTRIBUTING.md](../../CONTRIBUTING.md#rendering-on-local-machine) for local dependencies and setup.

## Build and deployment

- The blog uses Jekyll. [.github/workflows/gh-pages.yml](../../.github/workflows/gh-pages.yml) builds it with Bundler and Node.js,
  then deploys the generated site from the public repository’s `main` branch to GitHub Pages.
- This custom build supports plugins outside GitHub Pages’ built-in set.
- Prefer Jekyll features and plugins compatible with this build over completely custom solutions.

## Local server

- Use `bundle exec jekyll serve --detach` to run the local server.
- When debugging or rendering a page, use the local server on localhost unless explicitly told to use production.
- Startup can take more than 10 seconds after some changes. Use a longer timeout, such as 20 seconds.
- Shut down a server you started when it is no longer needed.

## Frontend verification

- For frontend changes, use Playwright MCP if available, and test in both Firefox and Chromium engines.
