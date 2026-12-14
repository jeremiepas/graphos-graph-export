# graphos-graph-export

[![ci](https://github.com/jeremiepas/graphos-graph-export/actions/workflows/ci.yml/badge.svg)](https://github.com/jeremiepas/graphos-graph-export/actions/workflows/ci.yml)

Graph export: Neo4j Cypher, GraphML, JSON / JGF.

Write a [graphos-types](https://github.com/jeremiepas/graphos-types) graph out
as Neo4j Cypher statements (or push them to a Neo4j server over its HTTP
API), as GraphML, or as `graph.json` / JSON Graph Format documents. File
outputs are written atomically. Community data comes from
[graphos-leiden](https://github.com/jeremiepas/graphos-leiden). Extracted from
[Graphos](https://github.com/jeremiepas/Graphos).

## Modules

| Module | Contents |
| --- | --- |
| `Graphos.Export.Neo4j` | `exportCypher`, `pushToNeo4j` and the Cypher statement builders |
| `Graphos.Export.GraphML` | `generateGraphML`, `exportGraphML` |
| `Graphos.Export.JSON` | `exportGraph`, `exportGraphWithLabels`, `exportSubgraphJSON`: `graph.json` / JGF serialisation |
| `Graphos.Export.CypherHash` | stable content hashes used by incremental Neo4j pushes |

## Example

```haskell
import Graphos.Graph (Graph)
import Graphos.Export.GraphML (exportGraphML)

writeGraphML :: Graph -> IO ()
writeGraphML g = exportGraphML g "graph.graphml"
```

## Using it

The package is not on Hackage yet. Depend on it from a `cabal.project`:

```cabal
source-repository-package
  type: git
  location: https://github.com/jeremiepas/graphos-graph-export.git
  tag: <commit or tag>
```

and add `graphos-graph-export` to your `build-depends`.

## Development

The dev shell is [devenv](https://devenv.sh) (GHC 9.10, cabal, HLS,
hspec-discover), the same toolchain as Graphos:

```console
devenv shell -- bash -c 'cabal build all --flag dev && cabal test all --flag dev'
```

`--flag dev` turns warnings into errors.

Until the packages are on Hackage, this repository's `cabal.project`
fetches `graphos-types`, `graphos-leiden` from GitHub with a
`source-repository-package` stanza pinned to a commit, so a fresh clone
builds on its own.

## Continuous integration

`.github/workflows/ci.yml` builds and tests every push and pull request on a
GitHub-hosted Ubuntu runner, with the toolchain from `devenv.nix`. Actions are
pinned to commit SHAs and the workflow token is read-only.

## Releasing to Hackage

Releases are manual; no workflow uploads anything. To publish a version:

1. Bump `version:` in `graphos-graph-export.cabal` and add a `CHANGELOG.md` entry.
2. For a package that depends on other `graphos-*` packages, publish those
   first and drop the `source-repository-package` stanzas from
   `cabal.project`.
3. `cabal check && cabal sdist`
4. `cabal upload dist-newstyle/sdist/graphos-graph-export-<version>.tar.gz` (candidate),
   check the candidate page, then `cabal upload --publish ...`.
5. `cabal haddock --haddock-for-hackage && cabal upload --documentation --publish dist-newstyle/graphos-graph-export-<version>-docs.tar.gz`
6. Tag the commit `v<version>` and push the tag.

Uploading needs the maintainer's Hackage credentials (`~/.config/cabal/config`
or `--token`); none are stored in this repository.

## License

MIT, see [LICENSE](LICENSE).
