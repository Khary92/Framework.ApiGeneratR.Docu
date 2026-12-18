# ApiGeneratR Documentation

The documentation of [ApiGeneratR](https://github.com/Khary92/Framework.ApiGeneratR), built with
[Docusaurus](https://docusaurus.io/) and published at
[khary92.github.io/Framework.ApiGeneratR.Docu](https://khary92.github.io/Framework.ApiGeneratR.Docu/).

## Structure

| Folder                     | Content                                                             |
|:---------------------------|:--------------------------------------------------------------------|
| `docs/setup`               | Global files, projects, dependencies, auth profiles, DI, channels   |
| `docs/quickstart-guide`    | Requests, handlers, events and client services step by step         |
| `docs/customization`       | Architecture, generated code, advanced options, diagnostics         |
| `src/pages`                | Start page                                                          |
| `static/img`               | Logo and diagrams                                                   |

## Local Development

```bash
npm install
npm start
```

Starts a local server with live reload.

## Build

```bash
npm run build
```

Writes the static site to `build`. Broken links fail the build.

## Deployment

```bash
GIT_USER=<GitHub username> npm run deploy
```

Builds the site and pushes it to the `gh-pages` branch.
