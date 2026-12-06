# Security notes — PyLaia 1.2.14+fork.20261206

Review dates: 2026-10-07, 2026-10-14, 2026-10-17, 2026-10-20 and 2026-10-28. Scope: this fork, dependency advisories, Windows packaging,
native language-model builds, local model loading and private CI configuration.
This is a targeted engineering review, not a formal penetration test or guarantee.

## Changes made

- Model/checkpoint loading defaults to PyTorch `weights_only=True`, with a fixed
  compatibility list for the activation/RNN classes, monitor enum and version
  string used by PyLaia. The list is never inferred from the input file.
- Model factories are checked against known PyLaia factories before any import.
  Regression tests verify malicious pickle payloads and `os.system`/`eval`
  descriptors are blocked without executing/importing their targets.
- Fully trusted legacy/custom files can explicitly opt in with
  `--common.allow_unsafe_pickle=true`. This permits arbitrary code execution and
  must never be enabled for files from an unknown or unverified source.
- Removed the inherited test-suite TLS-certificate bypass.
- Fresh-install CI caught an older `setuptools` from the PyTorch wheel index
  (PYSEC-2025-49 / PYSEC-2026-3447). Only Torch/TorchVision are fetched from that
  index; other dependencies resolve from PyPI. Setuptools is pinned to 84.2.1,
  and builds require at least 83, preventing that vulnerable version from remaining.
- GitHub CI has read-only repository permissions and actions pinned to verified
  commit IDs. The old GitLab/public publishing pipeline was removed; it remains
  recoverable in Git history. No automatic public package or documentation upload.
- Native builds use SHA-256-verified PyPI source archives, modern Cython/pybind11,
  exact local KenLM headers (not upstream HEAD), and UTF-8 Windows file paths.
  Patched wheels are explicitly marked `+pylaia1`; source archives and upstream
  licenses accompany the Windows bundle.
- Project runtimes updated to CPython 3.13.16 and 3.14.8, downloaded using Python's
  installation manager with successful official index-signature verification.
  Global Python installations and system PATH were not changed.
- Windows CUDA interpreter shutdown releases PyTorch's RNN dropout cache using
  the pinned version's `_C._cudnn_clear_dropout_state()` binding. This avoids a
  reproduced native exit failure without disabling cuDNN or changing dropout.
  The handler does not initialize CUDA, alter computation or force a success code;
  it is only registered on Windows CUDA builds. Computation/CUDA/cuDNN DLLs are
  unchanged; the separate 3.15 Python-binding rebuild is described below.

## Checks

### Python and dependency refresh (2026-12-06, 1.2.14)

- Install the signature-verified official Python 3.15.2 runtime; refresh 38
  dependencies using the exact constraints in `ci/dependency-constraints.txt`.
- Replace local SymPy, W&B and PyYAML wheels with official SHA256-verified
  upstream wheels. SymPy 1.15.0rc3 is an upstream release candidate, cwevals
  0.0.1b3 remains a beta, and W&B 0.31.3/PyYAML 6.0.4 are stable releases.
- Keep PyTorch 2.15.0/TorchVision 0.29.2 official CPU/CUDA wheels and the
  Flashlight/KenLM Windows build recipes; no changes to cuDNN or dropout.

### Dependency refresh (2026-11-15, 1.2.13)

- Update filelock 4.2.10, xxhash 4.1.0, coverage 7.17.3, regex 2026.11.9,
  Ruff 0.17.5 and markdown-it-py 4.3.0.

### Python 3.15 maintenance release (2026-11-07, 1.2.12)

- Refresh 32 packages using the versions in ci/dependency-constraints.txt.
- Verify the official Windows x64 python-bidi wheel against the PyPI SHA256.
- Package Python 3.15 for Windows CPU and CUDA. GitHub CI uses Python 3.15.

### Optional cwevals/W&B refresh (2026-10-28, 1.2.11)

- Upgrade cwevals to 0.0.1b3 from SHA256-verified official wheel/source archives.
- Rebuild optional W&B as 0.31.0+pylaia2 with an exact cwevals 0.0.1b3 requirement.
  Only version/dependency metadata, the public version string and RECORD change;
  original algorithms, native backend and licenses are preserved.
- Keep previous wheel revisions and release archives; exclude superseded optional
  wheels from the new bundle. Local CPU/GPU and Python 3.14 results accompany the
  release. CI is not run or pushed. No live cloud service or account is used.

### Dependency refresh (2026-10-28, 1.2.10)

- Upgrade jsonargparse 4.53.0, setuptools 84.2.1, pytest 9.2.0, tox 4.67.4,
  virtualenv 21.15.1, Ruff 0.17.3, cachetools 7.2.7, pyproject-api 1.12.2,
  python-discovery 1.6.7, platformdirs 4.14.0, certifi 2026.10.23 and wcwidth 0.9.4.
- Keep official PyTorch 2.15 bindings, original model code and all five commands.
  Validation is local CPU/GPU on Python 3.15 plus Python 3.14 compatibility;
  CI is not run or pushed, at the user's request. Final results accompany the build.

### Official PyTorch 2.15 migration (2026-10-28, 1.2.9)

- Use official PyTorch 2.15.0 CPU/CUDA 13.2 wheels on Python 3.14/3.15, matching
  TorchVision 0.29.2 and TorchAudio 2.11.1 on 3.14. No locally rebuilt Torch DLLs
  are included in this release. The old 2.14.1 recipes below are historical.
- Pin official Windows wheel SHA256 values and verify installed native binding/
  computation files against RECORD. Keep plain-Torch main/worker-thread backward
  and normal-exit regressions, independent of importing PyLaia.
- Preserve the local SymPy/mpmath and optional W&B/cwevals pairs, safe checkpoint
  loading, original names/commands, enabled cuDNN and unchanged model dropout.
- Plain official 2.15.0+cu132 passes main/worker-thread autograd and normal exit
  on Python 3.15 without PyLaia. The separate plain cuDNN LSTM/dropout shutdown
  still reproduces exit 0xC0000409, so the existing PyLaia exit-cache cleanup is
  retained. It does not replace a binding or disable cuDNN/dropout.
- The user requested local CPU/GPU validation and no CI execution. No new CI
  success is claimed. The workflow definition is updated, but is not dispatched
  or pushed as part of this local release. Results accompany the final build.
- Final local full suites: Python 3.15 CPU 1296 passed/16 skipped/2 xfailed;
  Python 3.15 CUDA 1346 passed/9 skipped/2 xfailed; Python 3.14 CUDA
  1350 passed/5 skipped/2 xfailed. All exited normally; unhandled thread warnings
  were treated as errors. Both Python versions passed the selected upstream
  SymPy suites (192 passed/23 skipped/2 xfailed). No known advisory findings in
  the resolved CPU/GPU test dependencies after normalization to base versions.
- A legacy pytest path object passed to pandas.read_csv needed conversion to a
  normal string under pandas 3.1. Only the test fixture was corrected; logger
  behavior and its assertions were not weakened.

### Runtime and test-tool maintenance (2026-10-20, 1.2.8)

- Upgrade filelock 4.2.4, python-bidi 0.6.12, setuptools 84.2.0 and pip 26.2.2.
- Upgrade cachetools 7.2.4, platformdirs 4.13.5, pyproject-api 1.12.0,
  python-discovery 1.6.4, tox 4.67.1, virtualenv 21.14.11 and Markdown 3.11.2.
- Synchronize older test environments with certifi 2026.10.19, xxhash 4.0.2
  and wcwidth 0.9.3, already used by the previous clean runtime installs.
- Retain exact local SymPy/mpmath and W&B/cwevals pairs, supported Python
  3.14/3.15, original package/command identity and enabled cuDNN/dropout.
- Native build recipes use the updated installer/build tools too. Existing
  tested native computation libraries are not independently replaced.

### Local SymPy/W&B compatibility pairs (2026-10-20)

- Build SymPy 1.14.0+pylaia1 against mpmath 1.4.1 and W&B 0.31.0+pylaia1
  against cwevals 0.0.1b2. This supersedes the older retained-version notes below.
- Pin upstream wheel/source SHA256 hashes. Verify original RECORD entries, reject
  unsafe paths, regenerate RECORD and preserve licenses/native bytes/executable
  permissions. Exact local tags prevent silently selecting an unpatched release.
- Only dependency metadata/version strings change; algorithms and Go/native
  backends are retained. Tests cover upstream SymPy numerical/lambdify cases,
  high-precision evaluation, PyTorch symbolic shapes/gradients on CPU/CUDA,
  offline W&B logging and mock-transport sync/async cwevals contracts.
- W&B stays optional, including the Windows installer's -WithWandb switch.
  No upload or live account/API testing is performed. cwevals is still a beta;
  test coverage is specific to this integration, not every upstream feature.

### Filelock and reproducible test-tool maintenance (2026-10-17)

- Upgrade filelock from 4.2.0 to 4.2.1. Pin the test toolchain's transitive
  dependencies: cachetools 7.2.3, distlib 0.4.4, platformdirs 4.13.3,
  pluggy 1.7.0, pyproject-api 1.11.7, python-discovery 1.6.3 and virtualenv 21.14.9.
- Preserve mpmath 1.3.0 and cwevals 0.0.1b1 with explicit metadata pins and
  regressions. SymPy still requires mpmath below 1.4; W&B 0.31.0 requires this
  exact cwevals beta. W&B remains optional and its integration test is offline.
- Python 3.14/3.15 support, production modules, original commands, native
  language-model wheels and corrected PyTorch bindings are unchanged.
- Historical audit/test results below apply to their stated releases. The new
  release has its own local test, advisory-audit and final artifact reports.

### Pillow and supported-runtime maintenance (2026-10-17)

- Upgrade Pillow to 13.0.0. The newly published
  [critical multi-frame image advisory](https://github.com/python-pillow/Pillow/security/advisories/GHSA-v9pv-5gc8-w2m6)
  includes 12.3.0 in its affected range and identifies 13.0.0 as patched.
  Historical clean advisory results below describe the knowledge available at
  their review date, not a guarantee that the older build remains vulnerability-free.
- Pin filelock 4.2.0, optional W&B 0.31.0, Ruff 0.17.1 and tox 4.66.0.
  W&B remains opt-in and its regression uses offline mode without uploading data.
- Python 3.13 is no longer a supported or bundled runtime. Python 3.14/3.15
  remain in CI. Existing 1.2.4 and older release archives are preserved.
- PyTorch 2.14.1 corrected bindings, official computation/CUDA/cuDNN libraries
  and the shutdown fix are unchanged; cuDNN and dropout remain enabled.

### Windows CI build maintenance (2026-10-14)

- The moving `windows-latest` image selected Visual Studio 2026/MSVC 19.51. The
  3.15 native rebuild fails at SLEEF's builtin-math compiler probe with a generator
  execution error; the same failure is reported in
  [vcpkg's tracker](https://github.com/microsoft/vcpkg/issues/51763). The local
  Visual Studio 2022 build passes configuration and compiles. CI now explicitly
  uses `windows-2022` (VS 2022), and both native launchers select VS major version 17.
  Both `windows-latest` and `windows-2025` routed to VS 2026 in the observed runs;
  the latter was not sufficient to select the older compiler image.
  No PyLaia tests or feature checks are forced to pass.
- The builder also verifies and explicitly selects the native `Scripts/ninja.exe`
  using a forward-slash CMake path. This alone did not resolve the VS 2026 failure.
- Native build failures emit a bounded diagnostic excerpt, not a complete native
  log or environment dump. Known credential environment values and URL passwords
  are redacted; assignment lines are excluded. Regression tests cover error
  retention, environment exclusion, redaction and Windows executable selection.
- These changes affect the rebuild tools and release metadata, not PyLaia's
  production modules, command names, model computation or cuDNN configuration.

### Python 3.15 ABI correction and dependency maintenance (2026-10-14)

- Deeper regression coverage found that the official Windows 3.15 **CPU** wheel
  also temporarily corrupts the thread-state dictionary pointer during Python
  autograd callbacks. Earlier passing CPU suites did not cover this invariant and
  are not sufficient evidence of a safe ABI. The official CUDA 13.2 wheel reproduces
  the same shutdown failure as CUDA 13.0/12.6. Uncorrected 3.15 wheels are now blocked.
- The corrected bindings are rebuilt from PyTorch 2.14.1 commit
  `5c4886908584029761b579af026dcfb627c84070` against actual CPython 3.15 headers.
  Source adjustments affect Windows CMake/build rules, not C++ computation algorithms.
  Official CPU/CUDA computation libraries and CUDA/cuDNN DLLs remain byte-identical
  to their SHA-256-verified source wheels. No native exception or exit code is suppressed.
- Plain Torch subprocess checks require aligned thread-state dictionary pointers
  inside Python backward callbacks, correct gradients and normal exit. These checks
  run without a PyLaia import and are shared by regression tests, CI and the installer.
  Both corrected binding variants pass these checks, including CPU callbacks in
  the CUDA build. Full release validation is recorded below.
- Development tools updated to pre-commit 4.7.0, Ruff 0.17.0 and tox 4.65.5. Runtime
  and optional dependencies were upgraded eagerly to current compatible releases,
  including filelock 4.1.2, fonttools 4.67.0 and the WandB dependency tree. PyTorch
  2.14.1 is still the latest stable release. SymPy's `mpmath<1.4` requirement is preserved.
- Installed dependency base-release audits on 3.13, 3.14 and 3.15 report no known
  advisories. Audit pins are derived from package metadata, including locally
  installed wheel versions; direct-file URLs do not bypass the base-release audit.
- Wheel assembly checks original and replacement SHA-256 hashes, rejects unsafe
  paths and unknown payload sources, preserves licenses/core files, regenerates
  wheel RECORD hashes, and refuses to overwrite an existing output. Seven packaging
  regression tests pass. Native SDK archives use pinned NVIDIA SHA-256 hashes;
  the SDK is task-local and never installs drivers or changes the system PATH.
- Native Protobuf 3.21.12 remains pinned by Torch's source commit. The published
  [C++ JSON use-after-free](https://github.com/protocolbuffers/protobuf/security/advisories/GHSA-h5g9-ghrj-76p5)
  was introduced in 4.22.0, not this branch; the
  [2022 C++ parsing DoS](https://github.com/protocolbuffers/protobuf/security/advisories/GHSA-8gq9-2x98-w8hf)
  is fixed by 3.21.6. This targeted advisory review is not a formal audit
  of all vendored binaries. Python Protobuf is independently updated to 7.36.2.

- Final full local regressions all complete with exit status 0 and no failed tests:

  | Runtime | Passed | Skipped | Expected failures |
  | --- | ---: | ---: | ---: |
  | Python 3.13.16 / official CPU | 1229 | 9 | 2 |
  | Python 3.14.8 / official CUDA 13.0 | 1276 | 5 | 2 |
  | Python 3.15.0 / corrected CPU | 1225 | 13 | 2 |
  | Python 3.15.0 / corrected CUDA 13.2 | 1272 | 9 | 2 |

  GPU runs retain cuDNN and unchanged dropout. Two single-process Gloo callback
  tests now pass and no longer skip on 3.15; this does not validate multi-process
  distributed training, which remains blocked on Windows 3.15.
- Fresh isolated installs from the validation bundle pass on both Python 3.15
  CPU and CUDA: manifest checksums, normal wheel assembly, `pip check`, plain
  Torch autograd callbacks/normal exit, real Flashlight/KenLM decoding with Unicode
  paths, safe checkpoint loading and GPU LSTM forward/backward with cuDNN enabled.
  The installer verifier also works with Python's isolated `-I` mode.
- Installed-wheel GPU smoke checks also pass on Python 3.13 and 3.14 with the same
  isolated verifier. A final advisory audit of the fresh 3.15 GPU environment finds
  no known vulnerabilities in the audited base releases.
- Original-versus-corrected wheel RECORD comparisons preserve 12,205 CPU and
  12,241 CUDA file entries byte-for-byte. Only the three Python-binding binaries,
  `torch/version.py` and distribution metadata differ, with RECORD regenerated.
  An offline WandB run also completes normally with the corrected 3.15 GPU build.

The following sections are historical validation records. Their original 3.15 CPU-only
support statement is superseded by the corrected-binding requirement above.

### NumPy maintenance update (2026-10-14)

- NumPy is pinned to 2.5.4, replacing 2.5.3. Official PyPI Windows x64 wheels
  are available for all three supported Python versions; SciPy 1.18.1 accepts
  this version. Other dependency requirements and production Python code are unchanged.
- Updated installed-environment advisory audit: no known vulnerabilities in
  auditable packages, including NumPy 2.5.4. Base releases of the locally versioned
  Torch/TorchVision/Flashlight/KenLM packages were checked separately, also without
  known advisories. The native-binary audit limitations below still apply.
- A pre-existing nondeterministic parity-test fixture was reproduced with both
  NumPy 2.5.3 and 2.5.4. With silence also listed as a lexical word and LM weight
  zero, repeated TorchAudio calls alone returned different word boundaries with
  identical tokens and scores. Only the test lexicon was corrected to exclude
  blank/silence as words; all token/word/timestep/score comparisons remain active.
  The adapter test module passed five consecutive runs on both 3.13 and 3.14.
- Installed-wheel upgrades on 3.13/3.14 CUDA and 3.15 CPU pass dependency checks,
  version assertions, native LM decoding and normal process exit. Both GPU checks
  retain cuDNN and RNN dropout. All 91 production files inside the new wheel are
  byte-identical to 1.2.1; entry points/Python constraints are unchanged, and NumPy
  is the only changed dependency requirement. Installed-package audits also report
  no known vulnerabilities in auditable dependencies for each of these environments.
- Full regressions with NumPy 2.5.4 all exit normally with status 0: Python 3.13
  CPU 1213 passed / 8 skipped / 2 expected failures; Python 3.14 CUDA 1259 / 5 / 2;
  Python 3.15 CPU 1207 / 14 / 2. The existing platform limitations remain unchanged.

### Python 3.15 extension (2026-10-14)

- Windows 3.15 support is explicitly **single-device CPU only**, as agreed with
  the repository owner. Python 3.13/3.14 retain CPU/CUDA support.
- Official Torch 2.14.1 CUDA 13.0 and CUDA 12.6 CPython 3.15 wheels reproduce a
  native `0xC0000005` autograd-thread shutdown failure with plain PyTorch alone.
  Explicit tensor/cache cleanup, early native engine shutdown, allocator changes
  and disabling autograd multithreading did not fix it. Those experimental probes
  are not shipped. No Torch/CUDA DLLs are patched, and no exit status is suppressed.
- CUDA installations/imports on Windows 3.15 are rejected before training. Gloo/DDP
  also reproduces a native crash; distributed Trainer configurations are rejected.
  Two inherited DDP helper tests skip on Windows 3.15 only, with an explicit reason;
  they remain active on older Python and Linux. Passing CPU tests is not GPU/DDP support.
- Python 3.15 decodes through a small offline Flashlight adapter derived from
  TorchAudio 2.11's BSD-2-Clause implementation. Original attribution/license is
  shipped. Python 3.13/3.14 retain their original TorchAudio backend. Parity tests
  compare tokens, words, timesteps and scores for lexicon and lexicon-free cases.
  Raw-pointer calls validate tensor device, dtype, contiguity, dimensions, token
  count and length bounds before entering native code.
- Python 3.15's locally built python-bidi 0.6.11 and PyYAML 6.0.3 use SHA-256-verified
  unmodified PyPI source archives. Their corresponding sources/licenses accompany
  the bundle; Rust/Cargo and MSVC are needed only to rebuild, not to install it.
- Updated 3.15 installed-environment advisory audit: no known vulnerabilities
  in auditable packages. Locally versioned Torch/Flashlight/KenLM require a separate
  advisory check of base releases; native/Rust internals are not formally audited.
- Final full local runs all exit normally with status 0 and no failed tests:

  | Runtime | Passed | Skipped | Expected failures |
  | --- | ---: | ---: | ---: |
  | Python 3.13.16 / CPU | 1213 | 8 | 2 |
  | Python 3.14.8 / CUDA 13.0 | 1259 | 5 | 2 |
  | Python 3.15.0 / CPU | 1207 | 14 | 2 |

  3.14 GPU tests retain cuDNN and dropout. The 3.15 skips include unavailable
  TorchAudio parity (parity runs on 3.13/3.14), GPU tests, known-crashing Windows
  DDP helpers and inherited unavailable pretrained files. No failed tests are
  converted into a passing exit code. CUDA 3.15 remains explicitly unsupported.
- Staged-source secret scan: no leaks. Generated environments, upstream test
  fixtures and downloaded binary caches are outside that source/history scan.

### Original 3.13/3.14 baseline (2026-10-07)

- `pip-audit 2.10.1`: no known advisories for auditable installed dependencies at
  review time. Local CUDA/native version suffixes are not found on PyPI; their
  base releases (Torch 2.14.1, TorchVision 0.29.1, Flashlight 0.0.7, KenLM 0.3.0)
  were checked separately with no known advisories. This does not independently
  prove the safety of patched/native binaries or audit CPython itself.
- `gitleaks 8.30.1`, checksum-verified official binary: no secrets found in the
  existing Git history. Staged changes are checked again before publication.
- Safe-loader regression tests, CPU/CUDA training/resume/fine-tuning workflow,
  and real language-model decoding on both supported Python versions.
- Final full local CPU suite: Python 3.13.16 — 1177 passed, 8 skipped, 2 expected
  failures; process exit status 0. The pre-fix Python 3.14.8 CUDA run reported
  1217 passed, 5 skipped and 2 expected failures but terminated with `0xC0000409`.
  That was not a successful full-run validation. The shutdown cleanup now passes
  all 28 targeted compatibility/model tests and exits with status 0, keeping
  cuDNN enabled and dropout unchanged. A separate-process test checks real GPU
  forward/backward and interpreter shutdown, not just test assertions.
- After the targeted fix, the full Python 3.14.8/CUDA run also exits with status 0:
  1223 passed, 5 skipped and 2 expected failures, with cuDNN enabled. No tests failed.
- Fresh Windows bundle installs pass dependency checks and native-decoder smoke
  tests on Python 3.13.16/CPU and 3.14.8/CUDA. Both fresh installs use setuptools
  84.0.0 and have no known advisories for auditable dependencies. Base releases for
  local Torch/native wheel versions were audited separately again.
- Installers create isolated environments, refuse to overwrite an existing
  installation folder and verify bundled-file checksums. Checksums detect
  corruption, not an attacker replacing both the files and manifest. The ZIP is
  not code-signed; compare its separately supplied SHA-256 checksum as well.

## Remaining limits

Restricted loading is not a sandbox; huge/malformed tensors, images, ARPA models
or archives can still exhaust resources or reach bugs in native libraries.
Only process trusted data and models. Keep the operating system and NVIDIA driver
updated. The default Python 3.15 CUDA installation requires a driver supporting
CUDA 13.2; Python 3.14 CUDA installations require CUDA 13.0 driver support.

WandB/network logging is opt-in. Ordinary training stays local, but installing
available dependencies contacts official PyTorch/PyPI services. The Windows build
includes Flashlight/KenLM locally and is not a fully offline PyTorch distribution.

Docker, Linux native language-model builds, multi-GPU training and free-threaded
CPython have not been verified by the local Windows run. Windows Python 3.15
supports single-device CPU/CUDA with the corrected bindings only; distributed
and multi-device execution are explicitly unsupported and blocked.
Inherited tests depending on unavailable external pretrained files remain skipped.
The cuDNN shutdown fix relies on an internal API of the pinned Torch release.
Retest its native cleanup and process exit when upgrading Torch. It is not a
guarantee for every driver, background-thread lifecycle or external integration.

Report sensitive findings privately to this repository's owner; do not include
credentials, private model files or training data in a public issue.

References: [PyTorch loading guidance](https://docs.pytorch.org/docs/2.14/notes/serialization.html),
[Python releases](https://www.python.org/downloads/).
