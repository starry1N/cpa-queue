# Wuta maintenance branch

This fork uses `wuta-maintenance` for independently maintained changes. The upstream default branch remains available as a reference.

## Source baselines

| Repository | Fork | Maintenance baseline |
| --- | --- | --- |
| CPA Queue | https://github.com/GaoMingHa0/cpa-queue | upstream commit `44680f12a1f65edb6c9d79cdee9b714fd599e30d`, plus the existing `0.3.5-wuta.2` extensions |
| CLIProxyAPI | https://github.com/GaoMingHa0/CLIProxyAPI | CPA `8.1.37`, commit `8dbe34fb595ef135f4b025807eb35d9c857e0dba` |
| CPAMP | https://github.com/GaoMingHa0/cpamp | CPAMP `2.0.0-rc.2`, commit `a67352428894579fb06416797b8d56153b45bd5e` |

Each local checkout uses `origin` for the personal fork and `upstream` for its original repository. Pushes default to `origin`. Core CPA and CPAMP are retained at the deployed source baselines; dynamic routing is still a design in [dynamic-routing-plan.md](dynamic-routing-plan.md), not an implemented feature.

## Updates

```sh
git switch wuta-maintenance
git fetch upstream --tags
git log --oneline HEAD..upstream/main
# Select a reviewed upstream commit or release, then merge it explicitly.
git merge <reviewed-upstream-ref>
# Run repository-specific checks before pushing or deploying.
git push origin wuta-maintenance
```

Fetching and merging source do not install a plugin or restart a production service. Preserve existing local extensions and resolve conflicts explicitly. Follow AGENTS.md and CONTRIBUTING.md for verification; deployment remains a separate operation. Do not commit credentials, runtime configuration, subscription links, user traffic, or production logs.

The module path and plugin metadata retain their upstream identity for compatibility. No release tag or automatic production update is created by establishing this branch.
