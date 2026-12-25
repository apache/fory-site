# Apache Fory™ Website

The source repository of static website for Apache Fory™: https://github.com/apache/fory.

## Installation

Use Node.js 22 or later and install the dependencies from the lockfile.

```bash
npm ci
```

### Local Development

```bash
npm run start-dev
```

The development server picks up most edits automatically. Use `npm run start-zh` to preview the Chinese site.

### Build

Run the build in an environment with Bash and Git available.

```bash
npm run build
```

Run `npm run serve` to preview the static files in `build/`. The shortcut `npm start` builds and serves the site in one step. Rebuild to see later edits.

### Release doc version

```bash
npm run docusaurus -- docs:version xxxx
```

> **Note:** This command also versions i18n docs automatically by copying  
> `i18n/<locale>/docusaurus-plugin-content-docs/current/`  
> to  
> `i18n/<locale>/docusaurus-plugin-content-docs/version-xxxx/`  
> for each locale with a `current/` docs directory.

## How to Contribute

Please read the [CONTRIBUTING](CONTRIBUTING.md) guide for instructions on how to contribute.

## LICENSE

[Apache License 2.0](./LICENSE).
