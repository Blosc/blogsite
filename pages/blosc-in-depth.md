<!--
.. title: What Is Blosc2?
.. slug: blosc-in-depth
.. date: 2026-11-25 11:11:07 UTC
.. tags:
.. link:
.. description:
.. type: text
-->

Blosc2 is a high-performance meta-compressor, open data container format, and compressed compute engine optimized for binary data. As the successor to the original Blosc library, it is designed for speed by leveraging multi-threading and SIMD instructions (SSE2, AVX2, AVX512, NEON, ALTIVEC). It uses a **blocking technique** to divide datasets into blocks that fit in CPU caches, dramatically reducing memory bus activity and [breaking down memory walls](https://www.blosc.org/posts/breaking-memory-walls/).

With a [large diversity of lossless and lossy codecs and filters](https://www.blosc.org/posts/bytedelta-enhance-compression-toolset/), Blosc2 lets developers fine-tune the balance between compression speed and ratio. It is a mature, BSD-licensed open-source project seeing **2–4 million monthly downloads in Python**, and is integrated into foundational scientific and AI tools including [PyTables](https://www.pytables.org), [h5py](https://www.h5py.org) (via [hdf5plugin](https://hdf5plugin.readthedocs.io)), [Zarr](https://zarr.dev), and deep-learning pipelines such as [DKFZ's nnU-Net](https://github.com/MIC-DKFZ/nnUNet).

Watch this introductory video to learn more about the foundations of Blosc2:

<div class="youtube-video align-center">
<iframe width="50%" height="315" src="https://www.youtube-nocookie.com/embed/ER12R7FXosk?rel=0&amp;wmode=transparent" frameborder="0" allow="encrypted-media" allowfullscreen></iframe>
</div>

## Core Compression & Storage

* **Optimized for Binary Data**: Uses shuffle, bit-shuffle, byte-delta, and precision-truncation (`TRUNC_PREC`, `INT_TRUNC`) filters that leverage data type information to improve compression ratios, with minimal overhead (max 32 bytes per chunk) on non-compressible data. Supports both lossless and [lossy compression](https://www.blosc.org/posts/blosc2-lossy-compression/), including ZFP for multidimensional data and Grok/OpenHTJ2K (JPEG 2000) for scientific imaging.

* **Multi-platform C Core**: [Written in C](https://www.blosc.org/c-blosc2/c-blosc2.html) (C-Blosc2 3.x) for Linux, macOS, Windows, and WebAssembly (WASM), with rich [Python bindings](https://www.blosc.org/python-blosc2/python-blosc2.html) and [smart thread scheduling](https://www.blosc.org/posts/when-more-threads-make-things-slower/) that eliminates unnecessary parallel startup overhead on small compression requests.

* **Large Persistent Containers**: Supports datasets up to 2^59 bytes (1/2 exabyte) via 64-bit super-chunks, backward-compatible variable-length super-chunks, memory-mapped (`mmap`) access, and [Frames](https://github.com/Blosc/c-blosc2/blob/main/README_CFRAME_FORMAT.rst) for serializing data in memory or on disk.

## Modern Data Containers

* **Multi-Dimensional Arrays (`NDim` / `NDArray`)**: Native support for n-dimensional datasets through its [NDim container](https://www.blosc.org/posts/blosc2-ndim-intro/), using a two-level partitioning scheme (chunks and blocks) for fast slicing—even on [sparse datasets](https://www.blosc.org/docs/Exploring-MilkyWay-SciPy2023.pdf)—along with near-NumPy [fancy indexing](https://www.blosc.org/posts/blosc2-fancy-indexing/), compressed [transposition](https://www.blosc.org/posts/optimizing-chunks-transpose/), and [concatenation](https://www.blosc.org/posts/blosc2-new-concatenate/).

<div class="youtube-video align-center">
<iframe width="50%" height="315" src="https://www.youtube-nocookie.com/embed/LvP9zxMGBng?rel=0&amp;wmode=transparent" frameborder="0" allow="encrypted-media" allowfullscreen></iframe>
</div>

* **Columnar Tables (`CTable`) & Indexed Queries**: [CTable](https://www.blosc.org/posts/ctable-blosc2-columnar-table/) is a compressed columnar table built on `NDArray` and `ListArray`, supporting typed schemas, nullable columns, Arrow-compatible `utf8()` strings, nested lists/structs, virtual and materialized columns, and zero-copy mask-based `where()` views. Automatic block-level min/max statistics and explicit indexes (`FULL`, `BUCKET`, `PARTIAL`) prune irrelevant blocks so [selective queries in `.b2z` files](https://www.blosc.org/posts/ctable-b2z-queries/) dramatically cut both I/O and CPU work.

<figure class="align-center">
<a href="https://www.blosc.org/posts/ctable-blosc2-columnar-table/">
<img src="/images/new-ctable-intro/ctable_compressed_columns_selective_queries.png" alt="CTable compressed columns and selective queries" style="width: 50%;">
</a>
</figure>

* **Hierarchical Stores (`TreeStore` / `.b2z`)**: Organize multiple arrays, tables, indexes, and variable-length metadata (`vlmeta`) in a filesystem-like hierarchy via [TreeStore](https://www.blosc.org/posts/new-treestore-blosc2/), stored in compact single-file `.b2z` archives or `.b2d` directories.

## Computing Directly on Compressed Data

* **High-Speed Lazy Compute Engine**: [Python-Blosc2](https://www.blosc.org/python-blosc2) is far more than a compression wrapper. Its [lazy evaluation engine](https://ironarray.io/blog/compute-bigger)—accelerated by `miniexpr` in [Python-Blosc2 4.0](https://ironarray.io/blog/miniexpr-powered-blosc2)—streams cache-sized blocks directly through the CPU without decompressing entire datasets into RAM. It supports broadcasting, reductions, [cumulative operations](https://www.blosc.org/posts/cumsum/), out-of-core linear algebra ([`matmul`](https://www.blosc.org/posts/optimizing-chunks-blosc2/) and [`tensordot`](https://www.blosc.org/posts/tensordot-pure-persistent/)), and [persistent lazy expressions](https://www.blosc.org/posts/persistent-reductions/) saved on disk.

* **Universal Compute Backend**: Using `blosc2.evaluate()` and `lazyexpr`, the same out-of-core compute engine operates directly across **NumPy, HDF5, Zarr, Xarray, and TileDB** arrays—even mixing formats in a single expression—and can also serve as a [JIT engine for pandas](https://www.blosc.org/posts/not-an-island-tabular-ecosystem/) (`engine=blosc2.jit`).

<figure class="align-center">
<a href="https://ironarray.io/blog/compute-bigger">
<img src="/images/blosc2-vs-others-compute.png" alt="Blosc2 vs others compute performance" style="width: 50%;">
</a>
</figure>

## Ecosystem Interoperability & Cloud Access

* **Array & Tabular Standards**: Python-Blosc2 aligns closely with the [Python Array API](https://data-apis.org/array-api/latest/) and implements the [Arrow PyCapsule protocol](https://www.blosc.org/posts/not-an-island-tabular-ecosystem/), enabling **DuckDB, Polars, pandas 3+, and PyArrow** to stream data directly from compressed `CTable` files without conversion—and allowing zero-friction ingestion via `CTable.from_arrow()` and `from_csv()`.

* **Unified Local & Remote Interface**: [`blosc2.open()`](https://www.blosc.org/posts/remote-local-objects/) provides a single streaming and persistent local-caching (`cache_dir`) interface across local and remote **Parquet, Zarr, HDF5, PyTables, and native Blosc2** datasets over HTTP, S3, or any `fsspec` filesystem. Queries fetch only the chunks or row groups they touch and automatically leverage persisted remote indexes without full downloads.

* **Cloud-Native Services**: Blosc2 also supports accessing cloud data directly via [`C2Array`](https://www.blosc.org/python-blosc2/reference/autofiles/c2array/blosc2.C2Array.__getitem__.html), the [Caterva2](https://github.com/ironArray/Caterva2) library, or [Cat2Cloud](https://ironarray.io/cat2cloud), enabling efficient remote analysis without downloading entire datasets locally.

<table>
<colgroup>
<col style="width: 40%;">
<col style="width: 60%;">
</colgroup>
<tbody>
<tr>
<td>
<figure class="align-center">
<a href="https://cat2.cloud/demo/roots/@public/examples/numbers_color.b2nd?roots=%40public#plugin">
<img src="/images/caterva2-screenshot.png" alt="Caterva2 screenshot" style="width: 100%;">
</a>
</figure>
</td>
<td>
<figure class="align-center">
<a href="https://cat2.cloud/demo/roots/@public/examples/large-dataset-indexing.ipynb?roots=%40public">
<img src="/images/jupyterlite-cat2-blosc2.png" alt="JupyterLite with Caterva2 and Blosc2" style="width: 100%;">
</a>
</figure>
</td>
</tr>
</tbody>
</table>

## Open, Extensible, and Evolving

* **Open Format & Dynamic Plugins**: Blosc2 is an [open, fully documented format](https://github.com/Blosc/c-blosc2/blob/main/README.rst#open-format), ensuring you are never locked into a proprietary solution. You can [register custom codecs and filters](https://www.blosc.org/posts/registering-plugins/) as dynamic plugins—such as the [OpenZL codec plugin](https://www.blosc.org/posts/openzl-plugin/)—while [Btune](https://ironarray.io/btune) uses machine learning to automatically select optimal compression parameters for your data.

* **Hardening C-Blosc2 (Sovereign Tech Agency Roadmap)**: Backed by a [€286,000 award from the Sovereign Tech Agency](https://www.blosc.org/posts/sta-award-blosc2/), we are bringing Blosc2's advanced capabilities directly into the foundational **C-Blosc2** library: formal open binary RFC specifications, native C containers (`DictStore`, `EmbedStore`, `CTable`), embedded zero-dependency `miniexpr` computation, intelligent slicing and chunk pruning, built-in data encryption, continuous OSS-Fuzz/security hardening, and open governance through the reactivated **Blosc Steering Council**—making the full Blosc2 stack natively accessible from C/C++, Rust, Julia, Go, and WebAssembly.

<figure class="align-center">
<a href="https://www.blosc.org/posts/sta-award-blosc2/">
<img src="/images/Blosc2-Project-STA.png" alt="Main goals of the Blosc2 project for the Sovereign Tech Agency" style="width: 75%;">
</a>
</figure>

For full technical plans, please refer to our [C-Blosc2 ROADMAP](https://github.com/Blosc/c-blosc2/blob/main/ROADMAP-TO-4.0.rst).

## Get Involved

The home for all Blosc-related libraries is on GitHub. You can download the source code, file tickets, ask questions, and contribute to the project there.

* **GitHub**: <https://github.com/Blosc>
* **C-Blosc2 Documentation**: <https://www.blosc.org/c-blosc2/c-blosc2.html>
* **Python-Blosc2 Documentation**: <https://www.blosc.org/python-blosc2/python-blosc2.html>
* **PyData Global 2025 Tutorial**: [Notebooks](https://github.com/Blosc/PyData-Global-2025-Tutorial) and [Video Recording](https://www.youtube.com/watch?v=tUvSI3EpTBQ&list=PLGVZCDnMOq0qmerwB1eITnr5AfYRGm0DF&index=81)
* **GitHub Discussions**: <https://github.com/Blosc/python-blosc2/discussions>

Stay informed about the latest developments by following us on our social networks:

* **LinkedIn**: <https://www.linkedin.com/company/blosc>
* **Mastodon**: <https://fosstodon.org/@Blosc2>
* **BlueSky**: <https://bsky.app/profile/blosc.org>
* **Mailing List**: <http://groups.google.com/group/blosc>

## Support Blosc for a Sustainable Future {#support-blosc}

Blosc is the result of countless hours of effort by dedicated developers and the generous backing of organizations like [NumFOCUS](https://numfocus.org), [ironArray SLU](https://ironarray.io), and the [Sovereign Tech Agency](https://www.sovereign.tech/). Financial contributions are critical for the long-term sustainability of open-source projects like Blosc.

Your support helps us continue development, maintenance, and innovation. Here are some ways you can contribute financially:

1. **NumFOCUS**: Blosc is a [fiscally sponsored project of NumFOCUS](https://numfocus.org/project/blosc), a nonprofit supporting open-source scientific computing.
2. **ironArray**: [ironArray SLU](https://ironarray.io) drives Blosc2 development and offers [commercial support and consulting services](https://ironarray.io/services).
3. **GitHub Sponsorship**: You can support us directly by clicking the ["Sponsor" button](https://github.com/sponsors/FrancescAlted) on GitHub.

Thank you for helping us build a sustainable future for the Blosc ecosystem!

-- The Blosc Development Team
