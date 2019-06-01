# Introduction

> Opinionated boilerplate that can be used to start a new static site project. JavaScript all the way down.

## Description

It's built around the [JAMstack][jamstack] idea with modern development tools as outlined in the [Front-end Developer Handbook 2019][handbook]. This project aims to set _sensible defaults_ for best practices of front-end development. This boilerplate favors core web technologies (HTML, CSS, and JavaScript) for a _'simple'_ developer experience.

## Vision
It tends to be on the [*front-end design side*][fed] from [the great divide][tgd] [gatekeepers][gate].

## Tech Stack

### Features ✨

* Uses [`11ty`][11ty] as a static site generator which compiles [`nunjucks`][nunjucks] templates
* Compiles SCSS [(`postcss`)][postcss], minifies [(`cssnano`)][cssnano] & prefixes [(`autoprefixer`)][cssnano]
* Linting with [`Stylelint`][stylelint] and browser scope [`browserslist`][browserslist]
* Minifies images using [`imagemin`](imagemin) and several [`plugins`][imagemin-plugins]
* Easily deployed to [`Netlify`][netlify]


### 11ty - Static Site Generator
Hand-coding™ is geat for one-pagers but if you need multiple pages, modularity and components based on the [atomic design][atomic-design] methology a static site generator is a must. Jekyll is really popular but Eleventy was created to be a JavaScript alternative to Jekyll. It doesn't need exhaustive `configuration` and works with lots of templating engines.

### PostCSS - Moving away from Sass
[I got tired of using Sass][sass], it appears to be the default in every project and worked with it in several projects without leveraging all of its features. That being said, long `.css` files aren't gonna cut it either. I was looking for a middle ground. Since I wanted this project to heavily evolve around JavaScript I still picked `postcss` and only used `plugins` that made sense in this project. I try to mainly use [native CSS features][css-features].

### Files - Automating asset compression
Asset (images, video's) optimization should be automated.

### Components
Progressive enhanced and [inclusive][inclusive-components].


[11ty]: https://www.11ty.io/]
[jamstack]: https://jamstack.wtf/
[handbook]: https://frontendmasters.com/books/front-end-handbook/2019/#1
[tgd]: http://bradfrost.com/blog/post/frontend-design/
[fed]: http://bradfrost.com/blog/post/frontend-design/
[gate]: http://www.heydonworks.com/article/reluctant-gatekeeping-the-problem-with-full-stack
[sass]: https://cathydutton.co.uk/posts/why-i-stopped-using-sass/
[css-features]: https://cssdb.org/
[atomic-design]: http://bradfrost.com/blog/post/atomic-web-design/
[inclusive-components]: https://inclusive-components.design/

[postcss]: https://postcss.org/
[cssnano]: https://cssnano.co/
[nunjucks]: https://mozilla.github.io/nunjucks/
[autoprefixer]: https://github.com/postcss/autoprefixer
[stylelint]: https://stylelint.io/
[browserslist]: https://github.com/browserslist/browserslist
[netlify]: https://www.netlify.com/
[imagemin]: https://github.com/imagemin/imagemin
[imagemin-plugins]: https://web.dev/use-imagemin-to-compress-images#plugins