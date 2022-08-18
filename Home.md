# Amethyst Githooked - githooked - xCykrix

## Table of Contents

- [Installation](#installation)

## Installation

Module Path: `https://raw.githubusercontent.com/amethyst-studio/githooked/main/mod.ts`

Versioned Path: `https://raw.githubusercontent.com/amethyst-studio/githooked/COMMIT_HASH/main/mod.ts`

##### Command Line Usage

Please use one of the following to install githooked. These provide you with different options for controlling the version utilized. You need to call this once when the repository is cloned.

```sh
deno run --no-check=remote --allow-run=deno,git --allow-read=.git,.git-hooks --allow-write=.git-hooks https://deno.land/x/githooked/mod.ts install
deno run --no-check=remote --allow-run=deno,git --allow-read=.git,.git-hooks --allow-write=.git-hooks https://raw.githubusercontent.com/amethyst-studio/githooked/main/mod.ts install
deno run --no-check=remote --allow-run=deno,git --allow-read=.git,.git-hooks --allow-write=.git-hooks https://raw.githubusercontent.com/amethyst-studio/githooked/COMMIT_HASH/mod.ts install
```


