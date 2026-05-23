# Nomos — Python packages

This repository is the home of the Nomos project's **Python** distributions
on PyPI. The TypeScript / Node packages live in the main monorepo at
[`auto-nomos/nomos`](https://github.com/varendra007/nomos) and ship to
`@auto-nomos/*` on npm.

| Package | PyPI | Source |
|---|---|---|
| [`nomos-sdk`](./sdk/) | [pypi.org/project/nomos-sdk](https://pypi.org/project/nomos-sdk/) | [`sdk/`](./sdk/) |

## Release

Each package ships on its own tag prefix. Pushing the tag triggers the
matching GitHub Actions workflow which builds the wheel + sdist and
publishes to PyPI via [trusted publishing](https://docs.pypi.org/trusted-publishers/)
(OIDC — no API token stored in repo secrets).

| Package | Tag pattern | Workflow |
|---|---|---|
| `nomos-sdk` | `sdk-v*` | [`.github/workflows/release-sdk.yml`](./.github/workflows/release-sdk.yml) |

Release example:

```bash
cd sdk
# bump version in pyproject.toml + CHANGELOG.md
git add . && git commit -m "release(sdk): 0.1.1"
git tag sdk-v0.1.1
git push origin main sdk-v0.1.1
```

## License

MIT — see [LICENSE](./LICENSE).
