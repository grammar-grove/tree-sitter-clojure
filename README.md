# tree-sitter-clojure

[![CI](https://github.com/grammar-grove/tree-sitter-clojure/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-clojure/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for Clojure, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Derived from the Clojure grammar of [Grammar Orchard](https://codeberg.org/grammar-orchard), itself derived from
[tree-sitter-clojure](https://github.com/clj-commons/tree-sitter-clojure) by sogaiu and contributors, whose grammar rules
it matches. Upstream changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the
last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- A NUL byte inside a string leaves an `ERROR` node: tree-sitter's generated lexer never matches NUL with a negated
  character class, which is how the string's contents are written.
- Metadata before a parameter list, as in `(defn f ^String [x])`, belongs to the vector, not to the function. This is
  what the Clojure reader does: metadata attaches to the form that follows it.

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

[MIT](LICENSE). The upstream grammar is dedicated to the public domain under CC0-1.0.
