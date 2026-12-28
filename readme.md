# Deno lock file maintenance ignores `minimumReleaseAge`

Reproduction for [renovatebot/renovate#41658](https://github.com/renovatebot/renovate/issues/41658).

## Current behavior

During lock file maintenance, [Renovate at fd57bdb](https://github.com/renovatebot/renovate/blob/fd57bdbc029c427b78d9c6d0af516d8201f11495/lib/modules/manager/deno/artifacts.ts) removes `deno.lock` and runs `deno install --frozen=false`.
Deno resolves `picocolors@~1.0.0` to 1.0.1 even though it is younger than the configured 1,500 days.

## Expected behavior

Renovate should pass the minimum age to Deno in minutes.
The regenerated lock file should keep 1.0.0.

## Reproduce

Run Renovate lock file maintenance on this repository, or compare the two commands directly in a clean checkout.
Removing the lock file before each install forces a fresh resolution.

```sh
rm deno.lock
deno install --frozen=false
git diff -- deno.lock

rm deno.lock
deno install --frozen=false --minimum-dependency-age=2160000
git diff -- deno.lock
```

Tested both commands with Deno 2.5.5 and 2.9.0.
The long delay separates two historical npm releases, 1.0.0 (2021-10-13) and 1.0.1 (2024-05-14).
Once 1.0.1 reaches 1,500 days on 2028-06-22, use `--minimum-dependency-age=2023-01-01` to repeat the Deno comparison with a fixed cutoff.
