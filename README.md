# docs.vlayer.app

This site is closed. It taught about thirty commands with options that the scanner never had, and sold plans that no longer exist. Every address leads to the [README of verification-layer](https://github.com/Francosimon53/verification-layer#readme), which is kept true to the command. The redirect is in `vercel.json`: remove it to open the site again.

It is built with [Docusaurus](https://docusaurus.io/).

## Installation

```bash
yarn
```

## Local Development

```bash
yarn start
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.

## Build

```bash
yarn build
```

This command generates static content into the `build` directory and can be served using any static contents hosting service.

## Deployment

Using SSH:

```bash
USE_SSH=true yarn deploy
```

Not using SSH:

```bash
GIT_USER=<Your GitHub username> yarn deploy
```

If you are using GitHub pages for hosting, this command is a convenient way to build the website and push to the `gh-pages` branch.
