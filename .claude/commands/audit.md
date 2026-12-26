---
name: audit
description: Audit the Ethil npm dependencies — vulnerabilities, outdated packages, packages imported but not declared, declared but unused, duplicates, and missing type definitions. Reports a prioritised action list and changes nothing without approval.
allowed-tools: Bash, Read, Grep, Glob
---

Audit this project's dependencies. **Read-only until the user approves**: do not run `npm audit fix`, `npm install`, `npm uninstall` or `npm update` on your own.

## Step 1 — Vulnerabilities

```bash
npm audit --json
```

Report counts by severity. For each critical / high finding: package, advisory, affected range, direct or transitive (and which direct dependency pulls it in), and whether `npm audit fix` resolves it without a major bump.

## Step 2 — Outdated packages

```bash
npm outdated
```

Table of current / wanted / latest. Flag anything a major version or more behind, and note known breaking changes for packages this repo relies on (express, mongoose, jsonwebtoken, joi, typescript).

## Step 3 — Declared vs used

Find every bare import in `src/`:

```bash
grep -rhoE "from ['\"][^./'\"][^'\"]*['\"]|require\(['\"][^./'\"][^'\"]*['\"]\)" src | sed -E "s/.*['\"]([^'\"]+)['\"].*/\1/" | sed -E "s#^(@[^/]+/[^/]+|[^@/][^/]*).*#\1#" | sort -u
```

Compare with `package.json`:

- **Imported but not declared** — works only through a transitive install and can break on any update (e.g. `dotenv` via `dotenv-cli`). Must be added.
- **Declared but never imported** — candidates for removal. Check config files and npm scripts before recommending (e.g. `nodemon`, `dotenv-cli` are used by scripts, not imports).
- **Two packages for one job** — e.g. `bcrypt` and `bcryptjs`. Recommend keeping one and say which call sites change.

Ignore Node built-ins (`crypto`, `fs`, `path`, …).

## Step 4 — Type definitions

For each runtime dependency, check whether it ships its own types before flagging it:

```bash
node -e "
const pkg = require('./package.json');
const all = { ...pkg.dependencies, ...pkg.devDependencies };
for (const dep of Object.keys(pkg.dependencies || {})) {
  let own = false;
  try { const p = require(dep + '/package.json'); own = !!(p.types || p.typings); } catch {}
  const at = '@types/' + dep.replace(/^@/, '').replace('/', '__');
  if (!own && !all[at]) console.log(dep, '-> no bundled types and no', at);
}
"
```

For anything listed, check that the `@types` package actually exists (`npm view @types/<name> version`) before recommending it. `@types/*` packages belong in devDependencies.

## Step 5 — Summary

Prioritised list:

1. **Critical / high vulnerabilities** — exact fix command; say if it needs a major bump.
2. **Undeclared imports** — `npm install <pkg>` commands.
3. **Duplicates and unused** — what to remove and what code changes with it.
4. **Outdated majors** — with migration notes.
5. **Safe updates** — minor / patch, and missing `@types`.

End by asking which of these to apply.
