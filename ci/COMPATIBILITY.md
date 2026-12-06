# Official compatibility wheels

PyLaia 1.2.14 uses unmodified official PyPI wheels: SymPy 1.15.0rc3 with mpmath
1.4.1, W&B 0.31.3 with cwevals 0.0.1b3, and PyYAML 6.0.4. SymPy is a release
candidate and cwevals is a beta. The Windows installer uses the hash-verified
files identified in `official-wheels.json`. W&B remains opt-in; use
`Install-PyLaia.ps1 -WithWandb` to install the bundled W&B/cwevals pair.

The historical `ci/build_compatibility.py` recipe produced SHA256-verified
local variants for older releases. It is preserved in the source repository but
is not used in this release:

- `sympy==1.14.0+pylaia1` requiring `mpmath==1.4.1`.
- `wandb==0.31.0+pylaia2` requiring `cwevals==0.0.1b3`.

Only the exact dependency requirement, public version string, dist-info name and
RECORD are changed. Existing Python algorithms, native/Go backend bytes, licenses
and executable permissions are preserved. This is a local compatibility rebuild,
not an upstream release or a claim that all upstream features have been validated.
Original sources and wheels plus the recipe accompany the historical bundles.

Regressions cover upstream SymPy numerical/lambdify tests, high-precision numeric
integration, PyTorch dynamic symbolic shapes and gradients on CPU/CUDA, offline
W&B/Lightning logging on CPU/CUDA and cwevals sync/async HTTP contracts using a
mock transport. No account login, network upload or live cloud API test is needed.
Python 3.15 uses the official PyTorch 2.15.0 bindings.

cwevals remains an upstream beta release.
W&B/OpenTelemetry can also print `shutdown can only be called once` after a
successful explicit backend teardown; it is a nonfatal duplicate-shutdown warning,
not a failed run or abnormal Python exit. Installation checks close the backend
before deleting their temporary logs.
Future versions require separate validation rather than a broad relaxed range.
