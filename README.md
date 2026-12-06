# wordcraft (Vibeclones mirror)

Hosted copies of the browser (WebAssembly) builds of [wordcraft](https://github.com/storytold/wordcraft), a Word-style word processor by ArtCraft. This repo only mirrors upstream release zips; the code is theirs.

- Latest: `/wordcraft/latest/`
- Specific version: `/wordcraft/v<version>/`
- Version list: `/wordcraft/versions.json`

Each version folder is the unmodified contents of upstream's `wordcraft-web-<version>.zip` release asset, including its license files. One exception: GitHub refuses files over 100 MB, so where a program file is over 95 MB, `scripts/shrink.py` stores it compressed (`.wasm.gz`) and adds a short script to `index.html` that unpacks it as the app loads. Upstream license: Apache-2.0. A scheduled workflow mirrors new releases.
