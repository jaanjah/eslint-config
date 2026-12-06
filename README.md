# @jaanjah/eslint-config

> [!WARNING]
> **This repository is archived and no longer maintained.** The
> `@jaanjah/eslint-config` package on npm is deprecated and will not receive
> updates.

Typescript [ESLint](https://eslint.org/) config for [JaanJah](https://github.com/JaanJah/).

Requires Node 20.x or higher to use.

## Usage

Install:
```sh
npm install --save-dev @jaanjah/eslint-config
yarn add --dev @jaanjah/eslint-config
```

Extend eslint configuration in your `eslint.config.ts` file
```ts
import config from '@jaanjah/eslint-config';

export default [...config];
```
