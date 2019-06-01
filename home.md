# Home

> Opinionated boilerplate that can be used to start a new static site project. JavaScript all the way down.

## Description

It's built around the [JAMstack][jamstack] idea with modern development tools as outlined in the [Front-end Developer Handbook 2019][handbook]. This project aims to set _sensible defaults_ for best practices of front-end development. This boilerplate favors core web technologies (HTML, CSS, and JavaScript) for a _'simple'_ developer experience.

### Features ✨

* Uses [`11ty`][11ty] as a static site generator which compiles [`nunjucks`][nunjucks] templates
* Compiles SCSS [(`postcss`)][postcss], minifies [(`cssnano`)][cssnano] & prefixes [(`autoprefixer`)][cssnano]
* Linting with [`Stylelint`][stylelint] and browser scope [`browserslist`][browserslist]
* Minifies images using [`imagemin`](imagemin) and several [`plugins`][imagemin-plugins]
* Easily deployed to [`Netlify`][netlify]

## Table of Contents
* [Introduction](https://github.com/dandevri/static-site-starter/wiki/introduction)
* [Getting Started](https://github.com/dandevri/static-site-starter/wiki/getting-started)
* Defaults
  * [Stylesheet](https://github.com/dandevri/static-site-starter/wiki/stylesheet)
  * [Typography](https://github.com/dandevri/static-site-starter/wiki/typography)
  * [Images](https://github.com/dandevri/static-site-starter/wiki/images)
  * [Features](https://github.com/dandevri/static-site-starter/wiki/features)
* [Audits](https://github.com/dandevri/static-site-starter/wiki/audits)
* [Deploy](https://github.com/dandevri/static-site-starter/wiki/deploy)

[jamstack]: https://jamstack.wtf/
[handbook]: https://frontendmasters.com/books/front-end-handbook/2019/#1

[postcss]: https://postcss.org/
[cssnano]: https://cssnano.co/
[nunjucks]: https://mozilla.github.io/nunjucks/
[autoprefixer]: https://github.com/postcss/autoprefixer
[stylelint]: https://stylelint.io/
[browserslist]: https://github.com/browserslist/browserslist
[netlify]: https://www.netlify.com/
[imagemin]: https://github.com/imagemin/imagemin
[imagemin-plugins]: https://web.dev/use-imagemin-to-compress-images#plugins