# NOVO Elements [![npm version](https://badge.fury.io/js/novo-elements.svg)](https://www.npmjs.com/package/novo-elements)

Bullhorn's Angular component library. [Demo and docs](https://bullhorn.github.io/novo-elements/docs/#/home).

## Develop

Requires Node 22.

```bash
git clone git@github.com:bullhorn/novo-elements.git
cd novo-elements
npm ci
npm start   # demo at http://localhost:4200, live-reloads library source
```

Before opening a PR: `npm run lint` and `npm test`.

Demo pages live in `projects/novo-examples`; each markdown file becomes a route. Rebuild with `npm run build:examples` (or `build:examples:watch`).

E2E tests: see [projects/novo-e2e/README.md](./projects/novo-e2e/README.md).

## Use in a project

```bash
npm install novo-elements
```

Styles: add `node_modules` to your Sass include paths, then `@import 'novo-elements/novo-elements';`.

To override built-in labels, extend `NovoLabelService` and provide it:

```ts
{ provide: NovoLabelService, useClass: MyLabelService }
```

## Contribute

PR titles must follow [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/). The type decides the release:

- `fix`, `perf`, `chore`: patch
- `feat`, `refactor`: minor
- `breaking`: major
- `docs`, `style`, `test`, `build`, `ci`: no release

Don't use `!` (e.g. `feat!:`); it releases nothing. Full rules: [CONTRIBUTING.md](./CONTRIBUTING.md). Release process: [RELEASE_PROCESS.md](./RELEASE_PROCESS.md).

Bugs and requests: [GitHub issues](https://github.com/bullhorn/novo-elements/issues).

## License

Copyright (c) forever [Bullhorn](https://www.bullhorn.com).

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
