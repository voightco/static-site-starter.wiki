## Prerequisites

Make sure you have [Node.js®]() installed in your machine. For detailed instructions: [Installing Node][install]

> You can also use [Node Version Manager (NVM)][nvm] to manage your node install.

## Install

Follow these steps to get started:

1. Clone the project

```shell
$ git clone https://github.com/dandevri/static-site-starter.git
```

2. Navigate to the project folder

```shell
$ cd static-site-starter
```

3. Install project-specific dependencies with:

```shell
$ npm install
```

4. Then do the

```shell
$ npm run dev
```

to start the live-reloadzz on a local development server.

## Folders

```
  |- _data/ < general metadata about the site
  |- _includes/ < components
  |- pages/ < pages and templates
  |- css/ < postcss transforms
  |- blog/ < posts written in markdown
  |- package.json < npm scripts
  |- .[..] < dotfiles for configuration or linting
```

[nodejs]: https://nodejs.org/en/
[install]: https://nodejs.org/en/download/package-manager/
[nvm]: https://github.com/nvm-sh/nvm