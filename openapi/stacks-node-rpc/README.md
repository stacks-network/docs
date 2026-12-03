# Node RPC OpenAPI spec for GitBook

Source: stacks-network/stacks-core `docs/rpc/` at commit `982320e04d8b53b7f69cc5ba963ea3fc0d25cd1f` (release tag `4.1.0`, 2026-11-25).
GitBook spec slug: `stacks-node-rpc-api-dereferenced-new` (org `hoh4mQXTl8NvI3cETroY`).

## Why the extra step

`redocly bundle` turns every schema file into a component named after the file (`contract-interface.schema`), next to the name `openapi.yaml` declares (`ContractInterface`). At 4.1.0 the bundle has 116 schemas, 56 of them duplicates; GitBook lists each one on the models page. `normalize.py` folds each file-named component into its declared name, renames the 4 that have no declared name (`GetStackerSetPox4`, `GetStackerSetPox5`, `Principal`, `StandardPrincipal`) and rewrites every reference. Result at 4.1.0: 60 schemas, 58 paths, same `redocly lint` result as upstream `openapi.yaml` (valid, 22 warnings).

## Rebuild

Run from a checkout of stacks-network/docs. Requires git, Node.js with npx, and Python 3.

```bash
COMMIT=982320e04d8b53b7f69cc5ba963ea3fc0d25cd1f
SHORT=${COMMIT:0:9}
OUT="$PWD/openapi/stacks-node-rpc"
TMP=$(mktemp -d)
git clone -q --filter=blob:none --no-checkout https://github.com/stacks-network/stacks-core "$TMP/core"
git -C "$TMP/core" sparse-checkout set docs/rpc
git -C "$TMP/core" checkout -q "$COMMIT"
cd "$TMP/core/docs/rpc"
npx -y @redocly/cli@2.19 bundle openapi.yaml -o "$TMP/bundle.json"   # 2.19 = the version stacks-core CI pins
python3 "$OUT/normalize.py" "$TMP/bundle.json" "$OUT/stacks-node-rpc.$SHORT.json"
npx -y @redocly/cli@2.19 lint "$OUT/stacks-node-rpc.$SHORT.json"
cd - >/dev/null
```

sha256 of `stacks-node-rpc.982320e04.json`: `9cdce4bc22df831d9fc6d94bb28a8d9aa2cd7b17d06f5b745d9993d2082db21d`

Previous build, kept until GitBook no longer points at it: `stacks-node-rpc.12ac3abeb.json` (stacks-core `12ac3abebc67cf2bfd286413a1d7db47cd9c7e5d`), sha256 `6fae49c3e9a6ec33f5f8495637a58d761be7c08f96ce8d3013a1bff9abfdfc6f`.

Older build, no longer referenced by GitBook since 2026-10-29 and safe to remove in a later PR: `stacks-node-rpc.b62be8ee9.json` (stacks-core `b62be8ee94f2a08dc58d5ff6809a6d08b813c3e9`), sha256 `6bfbdf37b0380126035dfe4e46c7fbf7b4f4e8000c6e0a2979808910a48c2b32`.

## Updating

When stacks-core changes `docs/rpc`, set `COMMIT` to the new commit (prefer a release tag's commit), rebuild, add the new file next to the old one, and point the GitBook spec at the new raw URL pinned to the docs merge commit. Old files can be removed once GitBook no longer points at them.
