# Open-Source Contributions

Pull requests across compilers, toolchains and the Windows on ARM64 ecosystem.

| Total PRs | Merged | Open |
|---|---|---|
| 115 | 59 | 20 |

**Focus areas:** AArch64 LLVM backend, Windows ARM64 / ARM64EC enablement, CI/CD and wheel builds, JIT crash debugging, NEON optimization.

**Related work**
- Kotlin/Native `mingw_arm64` host target (experimental branch): [MugundanMCW/kotlin@kotlin_native_mingw_arm64](https://github.com/MugundanMCW/kotlin/tree/kotlin_native_mingw_arm64)
- [Core Collective: Windows on ARM working group](https://github.com/CoreCollective-dev/windows-on-arm-wg)

> Statuses are a snapshot and may have changed. Closed means closed without merging.


## Compiler and toolchain (LLVM, llvmlite, Meson, Boost.Context)

| PR | Description | Status |
|---|---|---|
| [llvm/llvm-project#208369](https://github.com/llvm/llvm-project/pull/208369) | [AArch64] Extend optimizeCrossBlock() to handle select-family instructions | Merged |
| [llvm/llvm-project#209100](https://github.com/llvm/llvm-project/pull/209100) | [AArch64] Fold vector select with power-of-2 bit-test to CMTST+BSP | Merged |
| [llvm/llvm-project#224187](https://github.com/llvm/llvm-project/pull/224187) | [AArch64] Prefer wider-immediate comparisons to avoid constant materialization | Merged |
| [llvm/llvm-project#217808](https://github.com/llvm/llvm-project/pull/217808) | [AArch64] Extend intra-block optimizer to handle TBZ/TBNZ | Open |
| [llvm/llvm-project#212033](https://github.com/llvm/llvm-project/pull/212033) | [AArch64] InsertSelect: Fold both diamond arms into chained CSEL-family instructions | Open |
| [llvm/llvm-project#221398](https://github.com/llvm/llvm-project/pull/221398) | [AArch64] Use CMN instruction for negative SUBS immediates | Draft (closed) |
| [numba/llvmlite#1472](https://github.com/numba/llvmlite/pull/1472) | Patch CompleteModel in AArch64 Oryon scheduling model | Merged |
| [numba/llvmlite#1427](https://github.com/numba/llvmlite/pull/1427) | Fix invalid fixup errors on Windows ARM64 | Merged |
| [numba/llvmlite#1387](https://github.com/numba/llvmlite/pull/1387) | Add support for building llvmlite wheels on Windows ARM64 | Closed |
| [mesonbuild/meson#14685](https://github.com/mesonbuild/meson/pull/14685) | Fix Flang stdlib linking for LLVM toolchain versions >= 19 | Merged |
| [boostorg/context#307](https://github.com/boostorg/context/pull/307) | CMake: Set correct assembler for MSVC ARM targets | Merged |
| [scipy/scipy#23332](https://github.com/scipy/scipy/pull/23332) | BLD: Add bigobj flag for MSVC to fix object file section limit | Merged |
| [numba/numba#10420](https://github.com/numba/numba/pull/10420) | CI support for building Numba on Windows ARM64 | Closed |
| [khmyznikov/PyEnv-WoA-State#43](https://github.com/khmyznikov/PyEnv-WoA-State/pull/43) | Add support building llvmlite wheels for Windows ARM64 | Merged |
| [khmyznikov/PyEnv-WoA-State#45](https://github.com/khmyznikov/PyEnv-WoA-State/pull/45) | Add support for building and releasing Numba wheels | Merged |

## Windows ARM64EC

| PR | Description | Status |
|---|---|---|
| [strukturag/libde265#490](https://github.com/strukturag/libde265/pull/490) | Add support for compiling Windows ARM64EC | Merged |
| [openresty/luajit2#265](https://github.com/openresty/luajit2/pull/265) | Add support for building Luajit2 on Windows ARM64EC | Open |
| [awslabs/aws-c-common#1230](https://github.com/awslabs/aws-c-common/pull/1230) | Add support for compiling Windows ARM64EC | Open |
| [awslabs/aws-checksums#108](https://github.com/awslabs/aws-checksums/pull/108) | Add support for compiling Windows ARM64EC | Open |

## Scientific and numerical libraries

| PR | Description | Status |
|---|---|---|
| [numpy/numpy#29215](https://github.com/numpy/numpy/pull/29215) | CI: Add support for building NumPy with LLVM for Win-ARM64 | Merged |
| [numpy/numpy#28141](https://github.com/numpy/numpy/pull/28141) | DOC: Add instructions to build NumPy on WoA | Merged |
| [scipy/scipy#23133](https://github.com/scipy/scipy/pull/23133) | CI: validate build on Win-ARM64 | Merged |
| [scipy/scipy#23403](https://github.com/scipy/scipy/pull/23403) | BUG: Skip installing gmpy2 (test deps) for Win-ARM64 | Merged |
| [scipy/scipy#23628](https://github.com/scipy/scipy/pull/23628) | DOC: Add instructions to build SciPy on WoA | Open |
| [scipy/scipy#22523](https://github.com/scipy/scipy/pull/22523) | DOC: Add instructions to build SciPy on WoA (earlier PR) | Closed |
| [OpenMathLib/OpenBLAS#5375](https://github.com/OpenMathLib/OpenBLAS/pull/5375) | Add CI support for building and validating OpenBLAS on WoA | Merged |
| [h5py/h5py#2653](https://github.com/h5py/h5py/pull/2653) | WHL: Enable support for building windows arm64 wheels | Merged |
| [h5py/h5py#2965](https://github.com/h5py/h5py/pull/2965) | Enable Windows ARM64 builds on CI | Merged |
| [h5py/h5py#2962](https://github.com/h5py/h5py/pull/2962) | Enable Windows ARM64 builds on CI | Closed |
| [scikit-image/scikit-image#7847](https://github.com/scikit-image/scikit-image/pull/7847) | CI: Add support for building wheels for Windows on ARM | Merged |
| [scikit-bio/scikit-bio#2272](https://github.com/scikit-bio/scikit-bio/pull/2272) | Add support for building WoA wheels | Closed |
| [hyperspy/hyperspy#3694](https://github.com/hyperspy/hyperspy/pull/3694) | Add CI support for testing Hyperspy on Windows ARM64 | Merged |
| [jax-ml/jax#40345](https://github.com/jax-ml/jax/pull/40345) | Add support for building Jaxlib on Windows ARM64 | Open |
| [librosa/librosa#2111](https://github.com/librosa/librosa/pull/2111) | Add support for testing librosa on Windows ARM64 | Open |
| [zarr-developers/numcodecs#872](https://github.com/zarr-developers/numcodecs/pull/872) | Add support for building and publishing Windows ARM64 wheels | Open |
| [dmlc/xgboost#11559](https://github.com/dmlc/xgboost/pull/11559) | Fix compilation of Xgboost on WoA | Merged |
| [dmlc/xgboost#11572](https://github.com/dmlc/xgboost/pull/11572) | Add support for building xgboost wheels on Win-ARM64 | Merged |
| [HugoMVale/odrpack-python#14](https://github.com/HugoMVale/odrpack-python/pull/14) | Add CI support for publishing Windows ARM64 wheels | Merged |
| [PySCeS/pysces#104](https://github.com/PySCeS/pysces/pull/104) | Add CI support for building PySCeS wheel on Win-ARM64 | Merged |
| [PySCeS/pysces#103](https://github.com/PySCeS/pysces/pull/103) | Add CI support for building PySCeS wheel on Win-ARM64 | Closed |
| [PySCeS/pysces#106](https://github.com/PySCeS/pysces/pull/106) | Enable test suite for Windows ARM64 | Merged |
| [styfenschaer/rocket-fft#23](https://github.com/styfenschaer/rocket-fft/pull/23) | Add Windows ARM64 support to upload workflow | Merged |
| [piskvorky/gensim#3622](https://github.com/piskvorky/gensim/pull/3622) | Add support for building gensim Win-ARM64 python wheels | Closed |
| [explosion/thinc#957](https://github.com/explosion/thinc/pull/957) | Add support for building Windows ARM64 wheels | Closed |
| [explosion/cython-blis#123](https://github.com/explosion/cython-blis/pull/123) | CI: Add support for building Win-ARM64 wheels | Closed |
| [explosion/cymem#52](https://github.com/explosion/cymem/pull/52) | Support cymem builds for WoA | Closed |
| [enthought/traits#1907](https://github.com/enthought/traits/pull/1907) | Add CI support for publishing traits wheels for Windows ARM64 | Closed |
| [scikit-learn-contrib/hdbscan#738](https://github.com/scikit-learn-contrib/hdbscan/pull/738) | Add support for building and publishing Windows ARM64 wheels | Open |

## AI / ML and data tooling

| PR | Description | Status |
|---|---|---|
| [PaddlePaddle/Paddle#79402](https://github.com/PaddlePaddle/Paddle/pull/79402) | Add support for building and testing Paddle on Windows ARM64 | Open |
| [tensorflow/tensorflow#124329](https://github.com/tensorflow/tensorflow/pull/124329) | Add support for building Tensorflow on Windows ARM64 CPUs | Closed |
| [huggingface/tokenizers#1869](https://github.com/huggingface/tokenizers/pull/1869) | ci: add support for building Win-ARM64 wheels | Merged |
| [openai/tiktoken#501](https://github.com/openai/tiktoken/pull/501) | Add support for building and testing tiktoken on Windows ARM64 | Open |
| [openai/tiktoken#412](https://github.com/openai/tiktoken/pull/412) | Add support for building TikToken WoA | Closed |
| [ggml-org/whisper.cpp#4040](https://github.com/ggml-org/whisper.cpp/pull/4040) | Add support for publishing Windows ARM64 binaries | Closed |
| [apache/arrow#48539](https://github.com/apache/arrow/pull/48539) | GH-47195: [Python][CI] Add support for building PyArrow library on Windows ARM64 | Open |
| [confluentinc/confluent-kafka-python#2190](https://github.com/confluentinc/confluent-kafka-python/pull/2190) | Add support for building confluent-kafka-python on Windows ARM64 | Open |
| [dbt-labs/dbt-extractor#142](https://github.com/dbt-labs/dbt-extractor/pull/142) | Add CI support for building and releasing Window ARM64 wheels | Open |

## Python packages and wheels

| PR | Description | Status |
|---|---|---|
| [opencv/opencv-python#1143](https://github.com/opencv/opencv-python/pull/1143) | Add CI support for building Windows on ARM wheels | Open |
| [opencv/opencv#27775](https://github.com/opencv/opencv/pull/27775) | BUG: Disable FP16 compilation while using MSVC on Windows ARM64 | Closed |
| [opencv/opencv#27702](https://github.com/opencv/opencv/pull/27702) | Avoid compiling FP16 intrinsic while using MSVC | Closed |
| [msgpack/msgpack-python#643](https://github.com/msgpack/msgpack-python/pull/643) | ci: add support for building windows on arm wheels | Merged |
| [redis/hiredis-py#225](https://github.com/redis/hiredis-py/pull/225) | Add support for building and releasing hiredis-py on Windows ARM64 | Merged |
| [redis/hiredis-py#232](https://github.com/redis/hiredis-py/pull/232) | Fix benchmarking for hiredis-py | Merged |
| [uber/h3-py#463](https://github.com/uber/h3-py/pull/463) | Add support for building h3-py wheel on WoA | Merged |
| [lexiforest/curl_cffi#603](https://github.com/lexiforest/curl_cffi/pull/603) | Add support for building curl_cffi wheels on WoA | Merged |
| [lexiforest/curl_cffi#608](https://github.com/lexiforest/curl_cffi/pull/608) | Add support for building Win-ARM64 wheels | Merged |
| [lexiforest/curl-impersonate#158](https://github.com/lexiforest/curl-impersonate/pull/158) | Add support for building binaries for Windows on ARM | Merged |
| [ICRAR/ijson#168](https://github.com/ICRAR/ijson/pull/168) | Add support for building and releasing ijson for Windows ARM64 | Merged |
| [pytries/marisa-trie#140](https://github.com/pytries/marisa-trie/pull/140) | Add support for building marisa-trie python library on Windows ARM64 | Merged |
| [s-yata/marisa-trie#144](https://github.com/s-yata/marisa-trie/pull/144) | Add support for building and testing marisa-trie on Windows ARM64 | Open |
| [closeio/ciso8601#178](https://github.com/closeio/ciso8601/pull/178) | Add support for building and testing ciso8601 on Windows ARM64 | Merged |
| [hajimes/mmh3#175](https://github.com/hajimes/mmh3/pull/175) | Add CI support for Windows ARM64 builds | Merged |
| [fastuuid/fastuuid#63](https://github.com/fastuuid/fastuuid/pull/63) | Add support for building and release Windows ARM64 wheels | Open |
| [ionite34/base2048#17](https://github.com/ionite34/base2048/pull/17) | Add support for building base2048 on Windows ARM64 | Open |
| [getlogbook/logbook#451](https://github.com/getlogbook/logbook/pull/451) | ci: add support for building windows arm wheels | Merged |
| [DataDog/dd-trace-py#14429](https://github.com/DataDog/dd-trace-py/pull/14429) | ci: add support for building dd-trace-py wheels on windows arm64 | Closed |
| [jamesturk/jellyfish#245](https://github.com/jamesturk/jellyfish/pull/245) | Add support for building and releasing jellyfish on Windows ARM64 | Closed |
| [mkleehammer/pyodbc#1442](https://github.com/mkleehammer/pyodbc/pull/1442) | Add support for building windows on arm wheels | Closed |
| [indygreg/python-zstandard#264](https://github.com/indygreg/python-zstandard/pull/264) | build: Fix Win-ARM64 failing jobs in CI | Closed |
| [google/re2#553](https://github.com/google/re2/pull/553) | Add support for building Google re2 python wheels for Win-ARM64 | Closed |
| [nightlark/swig-pypi#175](https://github.com/nightlark/swig-pypi/pull/175) | Add support for building Windows on ARM wheels | Closed |
| [paramiko/paramiko#2593](https://github.com/paramiko/paramiko/pull/2593) | Modify cryptography dependency for Windows ARM64 compatibility | Closed |

## C / C++ libraries and build systems

| PR | Description | Status |
|---|---|---|
| [davisking/dlib#3164](https://github.com/davisking/dlib/pull/3164) | Add support for building dlib on Windows ARM64 | Merged |
| [uclouvain/openjpeg#1623](https://github.com/uclouvain/openjpeg/pull/1623) | Add support for building Openjpeg on Windows ARM64 | Merged |
| [jbeder/yaml-cpp#1410](https://github.com/jbeder/yaml-cpp/pull/1410) | Add support for building and testing yaml-cpp on Windows ARM64 | Merged |
| [marzer/tomlplusplus#290](https://github.com/marzer/tomlplusplus/pull/290) | Add support for building and testing Windows ARM64 | Merged |
| [libgeos/geos#1385](https://github.com/libgeos/geos/pull/1385) | Add CI support for building and testing Geos on Windows ARM64 | Merged |
| [libgeos/geos#1429](https://github.com/libgeos/geos/pull/1429) | Fix GEOS benchmarking on Windows | Merged |
| [hunspell/hunspell#1081](https://github.com/hunspell/hunspell/pull/1081) | Add support for compiling Hunspell on Windows ARM64 | Merged |
| [BrianGladman/mpir#32](https://github.com/BrianGladman/mpir/pull/32) | Add support for compiling MPIR on Windows ARM64 | Merged |
| [DataDog/libddwaf#440](https://github.com/DataDog/libddwaf/pull/440) | Add support for building and testing windows arm64 | Merged |
| [google/brotli#1294](https://github.com/google/brotli/pull/1294) | Add support for packaging brotli releases on Windows ARM64 | Merged |
| [google/brotli#1459](https://github.com/google/brotli/pull/1459) | Add support for testing Brotli on Windows ARM64 | Closed |
| [MarkusJx/prebuilt-boost#26](https://github.com/MarkusJx/prebuilt-boost/pull/26) | feat: Add support for windows arm64 prebuilt-boost | Merged |
| [fmtlib/fmt#4701](https://github.com/fmtlib/fmt/pull/4701) | Add support for building and testing fmt on Windows ARM64 | Closed |
| [gabime/spdlog#3550](https://github.com/gabime/spdlog/pull/3550) | Add CI support for building and testing Windows ARM64 | Closed |
| [pnggroup/libpng#851](https://github.com/pnggroup/libpng/pull/851) | Add CI support for testing libpng on Windows ARM64 | Closed |
| [mm2/Little-CMS#563](https://github.com/mm2/Little-CMS/pull/563) | CI: Enable CI workflow for testing on Windows ARM64 | Closed |
| [madler/zlib#1078](https://github.com/madler/zlib/pull/1078) | CI: Enable CI for CMake Builds on Windows on ARM | Closed |
| [meta/zstd#4425](https://github.com/meta/zstd/pull/4425) | Add CI setup for packaging Windows on ARM artifacts | Closed |
| [swig/swig#3412](https://github.com/swig/swig/pull/3412) | Add CI support for testing Swig on Windows ARM64 | Closed |
| [RenderKit/embree#573](https://github.com/RenderKit/embree/pull/573) | Include Windows header and define NOMINMAX for Windows ARM64 builds | Closed |
| [CGAL/cgal#9553](https://github.com/CGAL/cgal/pull/9553) | WIP: Needs validation of changes | Draft (closed) |
| [ArtifexSoftware/mupdf#83](https://github.com/ArtifexSoftware/mupdf/pull/83) | Add support for building mupdf on Windows ARM64 | Closed |
| [FreeCAD/FreeCAD-LibPack#62](https://github.com/FreeCAD/FreeCAD-LibPack/pull/62) | Add support for building IfcOpenShell library | Closed |

## Desktop applications

| PR | Description | Status |
|---|---|---|
| [qgis/QGIS#63956](https://github.com/qgis/QGIS/pull/63956) | Add support for QGIS Crash Handler on Windows ARM64 | Merged |
| [neovim/neovim#35345](https://github.com/neovim/neovim/pull/35345) | ci: Add support for building windows on arm packages | Merged |
| [LibreCAD/LibreCAD#2277](https://github.com/LibreCAD/LibreCAD/pull/2277) | CI: Add support for building LibreCAD binaries for windows arm64 | Merged |
| [TeXworks/texworks#1110](https://github.com/TeXworks/texworks/pull/1110) | Add support for building Texworks on Windows ARM64 | Merged |
| [openscad/openscad#7116](https://github.com/openscad/openscad/pull/7116) | Add support for building Openscad on Windows ARM64 | Open |
| [mRemoteNG/mRemoteNG#2728](https://github.com/mRemoteNG/mRemoteNG/pull/2728) | Add support for building mRemoteNG on Windows ARM64 | Merged |
| [mRemoteNG/mRemoteNG#2734](https://github.com/mRemoteNG/mRemoteNG/pull/2734) | fix native build for Windows-x64 | Merged |
| [mRemoteNG/mRemoteNG#2766](https://github.com/mRemoteNG/mRemoteNG/pull/2766) | ci: fix T4 template transform by adding EnvDTE and Interop references | Merged |
| [mRemoteNG/mRemoteNG#2807](https://github.com/mRemoteNG/mRemoteNG/pull/2807) | Add ARM64 support for .NET runtime detection | Merged |
| [srwi/EverythingToolbar#660](https://github.com/srwi/EverythingToolbar/pull/660) | Add support for building EverythingToolbar on Windows ARM64 | Merged |
