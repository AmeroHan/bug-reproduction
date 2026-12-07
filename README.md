# Oxlint type-check bug reproduction

> [!TIP]
>
> Clone this branch:
>
> ```bash
> git clone --branch oxlint-type-check-ignore-lib --single-branch https://github.com/AmeroHan/bug-reproduction.git
> ```

Oxlint fails to report a type error when a dependency package uses APIs not covered by the `compilerOptions.lib` of the importer's tsconfig.json.

`@my/dependency-package`'s [`lib`](dependency-package/tsconfig.json) is `["ESNext", "DOM"]` and uses `TextEncoder` API, while `@my/main-package`'s [`lib`](main-package/tsconfig.json) is `["ESNext"]` and imports `@my/dependency-package`.

Oxlint should report "Cannot find name 'TextEncoder'." but doesn't.

```bash
pnpm install

pnpm check:oxlint # => oxlint --type-aware --type-check
# NO ERROR

pnpm check:tsc # => pnpm -r check:tsc
# type error reported

pnpm check:tsrs # => pnpm -r check:tsrs
# type error reported

pnpm check:tsrs:fast # => pnpm -r check:tsrs:fast
# type error reported
```
