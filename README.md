# Bright UI

An experimental, production-oriented Web Component UI library focused on:

- WCAG-compliant components
- white-label styling through design tokens and CSS custom properties
- framework-agnostic Web Components
- first-class React support

The package currently contains only the project foundation. Components,
design tokens, documentation, and React wrappers will be introduced
incrementally.

## Open Source

Bright UI is open source and available under the [MIT License](LICENSE).
Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the
current contribution workflow.

## Requirements

- Node.js 20.12 or newer
- npm 10 or newer

## Commands

```sh
npm install
npm run check
npm run build
npm run pack:check
```

The package is published as `bright-elements`:

```sh
npm install bright-elements
```

## Test The Package Locally

Build a local package tarball:

```sh
npm run build
npm pack
```

Then install the generated `.tgz` file from a React project:

```sh
npm install /absolute/path/to/bright-ui/bright-elements-0.0.0.tgz
```

## Publishing

The package runs its typecheck and production build automatically before
publishing.

The product name remains **Bright UI**, while the npm package is named
`bright-elements`. A future scoped package can use a name such as
`@bright-ui/bright-elements`, but npm treats that as a separate package.

## Naming Conventions

JavaScript exports use PascalCase because hyphens are not valid in JavaScript
identifiers:

```ts
import { BrightButton } from 'bright-elements';
```

Custom Element tag names use kebab-case:

```html
<bright-button>Continue</bright-button>
```

## Planned Package Shape

The first component will establish the final conventions for:

- component registration and public exports
- React wrappers
- accessibility tests
- JSON design tokens compiled to CSS custom properties
- component documentation
