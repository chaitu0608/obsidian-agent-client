# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.26.3, Python 3.12 (uv), npm 11.9.0 |
| Overall | **Build and 267 tests passed** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| install | PASS | 13s | `npm ci --no-audit --no-fund` |
| build | PASS | 4s | `npm run build 2>&1 \| tail -5` |
| test | PASS | 1s | `npm test 2>&1 \| tail -15` |

## What this means

`npm ci`, the plugin build and `npm test` pass: 267 tests in 14 files, 0 failures.

## Output

<details><summary>install — PASS</summary>

```text
added 490 packages in 13s
```

</details>

<details><summary>build — PASS</summary>

```text
> obsidian-agent-client@0.13.2 build
> tsc -noEmit -skipLibCheck && node esbuild.config.mjs production
```

</details>

<details><summary>test — PASS</summary>

```text
> obsidian-agent-client@0.13.2 test
> vitest run
 RUN  v4.1.8 .
 Test Files  14 passed (14)
      Tests  267 passed (267)
   Start at  17:33:17
   Duration  663ms (transform 1.42s, setup 0ms, import 2.13s, tests 155ms, environment 1ms)
```

</details>


## Agent Stack guide check

Install path (Community plugins → Agent Client) and agent presets match the README.
