## Quick Start

### Setup Node.js

It's recommended you use NVM so you don't have to manage multiple Node.js versions yourself:

- Bash: [nvm](https://github.com/nvm-sh/nvm)
- Fish: [nvm.fish](https://github.com/jorgebucaran/nvm.fish)
- Zsh: [zsh-nvm](https://github.com/lukechilds/zsh-nvm)

When you have NVM setup, run the following commands:

```sh
# cd into data portal frontend directory
cd frontend/

# installs Node.js version defined in `.nvmrc`
nvm install

# uses project defined Node.js version
nvm use

# install pnpm globally
npm -g install pnpm

# install project dependencies
pnpm install
```

## Start Dev Server

The npm script `dev` can be used for starting the data portal dev server:

```sh
pnpm dev
```