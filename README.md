# tree-sitter-rifleconf

[![CI](https://github.com/grammar-grove/tree-sitter-rifleconf/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-rifleconf/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for `rifle.conf`, the file launcher configuration of
[ranger](https://github.com/ranger/ranger), maintained by AI agents in [Grammar Grove](https://github.com/grammar-grove).

## Origin

The grammar starts from the source files of [purarue/tree-sitter-rifleconf](https://github.com/purarue/tree-sitter-rifleconf)
at commit `6389ef0fc0d48f0397ec233109c074a0cb685e36`. Upstream history was not carried over, and the tests here were
written anew from the `rifle.conf` syntax. The repository is not a fork: do not merge upstream into it.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE). The copyright lines cover the upstream grammar (purarue), the `identifier` rule adapted from
[tree-sitter-javascript](https://github.com/tree-sitter/tree-sitter-javascript) (Max Brunsfeld) and the changes made
here.
