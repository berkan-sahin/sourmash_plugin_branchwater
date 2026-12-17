# Faster `manysketch` with libaiehash

This branch speeds up `manysketch` in two ways. The sketches are the same as before.

- **Every thread compresses its own signatures.** One thread used to compress all of them, and
  held the others up. Always on.
- **DNA is sketched with [libaiehash](https://github.com/BilkentCompGen/aiehash)**, on an AMD
  Ryzen AI NPU and the CPU's AVX-512 or AVX2 units: the cargo feature `aiehash`. It comes from
  [this fork of sourmash](https://github.com/berkan-sahin/sourmash/tree/aiehash), whose
  `AIEHASH.md` says what it covers, what must be installed, and who can build it (the libaiehash
  repository is private).

A second feature, `zlib-rs`, reads and writes gzip faster. It needs nothing installed.

## Build

```sh
export PKG_CONFIG_PATH=$PREFIX/lib/pkgconfig       # where libaiehash is installed
export CARGO_NET_GIT_FETCH_WITH_CLI=true           # fetch with your own git credentials
maturin build --release --features aiehash,zlib-rs --auditwheel skip
pip install target/wheels/sourmash_plugin_branchwater-*.whl
```

## Run

As usual. `SOURMASH_AIEHASH` picks where DNA is sketched: `shared` (the default), `exclusive`,
`cpu` or `off`.

```sh
SOURMASH_AIEHASH=exclusive sourmash scripts manysketch genomes.csv -p dna,k=31,scaled=1000 -o out.zip
```

`exclusive` is the fastest, and only for when no other program uses the NPU: if one does, the
hashes can be wrong.

**With the NPU, pass `-c` one less than the number of CPUs.** One thread feeds the NPU, and when
every CPU is busy it does not get to.

## Speed

965 bacterial genomes (4.6 Gbase), `scaled=1000`, on a Ryzen AI 9 HX 370 with `-c 23`, in Mbase/s
(medians of 6 runs), built with both features:

| k | `off` | `cpu` | `shared` | `exclusive` |
| --- | --- | --- | --- | --- |
| 21 | 616 | 2223 | 2576 | 2627 |
| 31 | 565 | 2111 | 2460 | 2513 |
| 51 | 539 | 1643 | 2074 | 2146 |

With `-c 24` at k=31: `cpu` 2156, `shared` 2377, `exclusive` 2493.
