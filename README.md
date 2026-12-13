# Storeino themes CLI Tool

This is a CLI for build storeino themes


## Getting started

```
npx @storeino/themes-cli
```

## Store credentials

The generated theme authenticates against the Storeino store API with a
`clientId` / `clientSecret` pair. **No credentials ship with the templates** —
use your own, and never commit them. Provide them with either:

- environment variables: `STOREINO_CLIENT_ID` and `STOREINO_CLIENT_SECRET`, or
- a `config/local.json` file (git-ignored by the generated `.gitignore`):

  ```json
  { "token": { "clientId": "...", "clientSecret": "..." } }
  ```

Environment variables take precedence over `config/local.json`, which takes
precedence over `config/<env>.json` (see [node-config](https://github.com/node-config/node-config/wiki/Configuration-Files)).

## Packages Used

[inquirer](https://github.com/SBoudrias/Inquirer.js) |



```sh
npm i inquirer