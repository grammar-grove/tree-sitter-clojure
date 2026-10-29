# tree-sitter-clojure-orchard

[![crates][crates]](https://crates.io/crates/tree-sitter-clojure-orchard)
[![pypi][pypi]](https://pypi.org/project/tree-sitter-clojure-orchard)
[![npm][npm]](https://www.npmjs.com/package/tree-sitter-clojure-orchard)

This is a tree-sitter grammar for Clojure.

### Using it

You can obtain this parser in various formats:
* as an archive from [the Releases page](/grammar-orchard/tree-sitter-clojure-orchard/releases), which contains all the generated files (bindings, parser code)
* as a Rust crate: `cargo add tree-sitter-clojure-orchard`
* as a Python package: `pip install tree-sitter-clojure-orchard`
* as an NPM package: `npm install tree-sitter-clojure-orchard`
* As a Git repository with check-in generated files, via the [GitHub mirror](https://github.com/grammar-orchard/tree-sitter-clojure-orchard)

### Contributing

Contributions are welcome, so are co-maintainers.

Unlike many grammar repositories, this one does not track generated files.
After cloning this repository, you'll need to run `tree-sitter generate` to obtain the parser.
If you want to use it via bindings, you'll also need to run `tree-sitter init`.

### Origin

This project was forked from https://github.com/sogaiu/tree-sitter-clojure, to [ease the use of and collaboration on this grammar](https://codeberg.org/grammar-orchard#for-contributors).

[crates]: https://img.shields.io/crates/v/tree-sitter-clojure-orchard?logo=rust
[pypi]: https://img.shields.io/pypi/v/tree-sitter-clojure-orchard?logo=pypi&logoColor=ffd242
[npm]: https://img.shields.io/npm/v/tree-sitter-clojure-orchard?logo=npm
