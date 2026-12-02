---
title: Hugo Modules Cheatsheet
linkTitle: Hugo Modules
description: A memo on pinning versions, offline builds, and common warnings.
weight: 10
icon: fa-solid fa-cube
search_keywords: [Hugo modules, go.mod, OINK, modules]
---

## Pin the version {#pin-version}

With Hugo Modules, pin an exact release tag in `go.mod`:

```bash
hugo mod get github.com/pgsty/oink@v1.8.0
```

> [!WARNING]
> Don't track `main`. A release tag plus `go.sum` keeps local and CI builds consistent.

## Verify the resolved version {#verify-version}

```bash
hugo mod graph | grep github.com/pgsty/oink
```

Clear `HUGO_MODULE_REPLACEMENTS` and Go workspace settings before a production build.

## Production build {#production-build}

```bash
export GOWORK=off HUGO_MODULE_WORKSPACE=off
unset HUGO_MODULE_REPLACEMENTS
hugo --cleanDestinationDir --gc --minify --environment production --printPathWarnings
```

This is a placeholder note; real warnings and fixes will be added later.
