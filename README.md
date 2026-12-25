<h1 align="center">Utils</h1>

<div align="center">

**🔧 Utilities to make my life better**

<br />

[![GitHub Release](https://img.shields.io/github/v/release/5ouma/utils?style=flat-square)](https://github.com/5ouma/utils/releases)
[![Release](https://img.shields.io/github/actions/workflow/status/5ouma/utils/release.yml?label=Release&style=flat-square)](https://github.com/5ouma/utils/actions/workflows/release.yml)
[![pre-commit](https://img.shields.io/github/actions/workflow/status/5ouma/utils/pre-commit.yml?label=pre-commit&style=flat-square)](https://github.com/5ouma/utils/actions/workflows/pre-commit.yml)

![Repobeats Analytics Image](https://repobeats.axiom.co/api/embed/d782636a7ff8da4b10a5eb4c9465b211d5f003d5.svg)

</div>

<br /><br />

## 🐙 GitHub Composite Actions

### 🔀 Auto Merge Release

```yml
jobs:
  job:
    runs-on: ubuntu-slim
    steps:
      - uses: 5ouma/utils/auto-merge-release@v0.14.0
        with:
          client-id: ${{ vars.CLIENT_ID }}
          private-key: ${{ vars.PRIVATE_KEY }}
          target-branch: tagpr-from- # Optional
          minimum-pr-gap: "50" # Optional
          pr-title-prefix-from: "Release:" # Optional
          pr-title-prefix-to: "chore(release):" # Optional
```

### 🏷️ Label Past Pull Requests

```yml
on:
  pull_request:
    types: [closed]

jobs:
  job:
    permissions:
      pull-requests: write
    if: ${{ github.event.pull_request.user.login == 'renovate[bot]' && github.event.pull_request.merged }}
    runs-on: ubuntu-slim
    steps:
      - uses: 5ouma/utils/label-past-pr@v0.14.0
        with:
          branch: renovate/ # Optional
          label: past-pr
```

### 🚸 pre-commit

```yml
jobs:
  job:
    runs-on: ubuntu-slim
    steps:
      - uses: 5ouma/utils/pre-commit@v0.14.0
        with:
          config: /path/to/pre-commit-config.yml # Optional
          token: ${{ secrets.GITHUB_TOKEN }} # Optional
```

> [!IMPORTANT]
> You need to install [pre-commit.ci lite](https://pre-commit.ci/lite) to commit the changes.

### 🍞 Setup Bun with Cache

```yml
jobs:
  job:
    runs-on: Ubuntu-Latest
    steps:
      - uses: 5ouma/utils/setup-bun-with-cache@v0.14.0
```

## 🏷️ Labeler

```yml
jobs:
  job:
    permissions:
      pull-requests: write
    runs-on: Ubuntu-Latest
    steps:
      - uses: fuxingloh/multi-labeler@v4
        with:
          config-repo: 5ouma/utils
```

<br />

## 🚸 pre-commit hooks

```yml
default_install_hook_types:
  - pre-push

repos:
  - repo: https://github.com/5ouma/utils
    rev: v0.14.0
    hooks:
      - id: upload-git-commit-notion
```

> [!IMPORTANT]
> You need [prek](https://prek.j178.dev) to run the hooks.

<br />

## 🎨 Renovate

```json
{
  "extends": ["github>5ouma/utils#v0.14.0", "github>5ouma/utils:labels#v0.14.0"]
}
```
