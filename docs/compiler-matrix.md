# Controlled compiler comparison

The Linux x86-64 comparison uses DMD 2.111.0/2.112.1/2.113.0 and LDC
1.41.0/1.42.0/1.43.0 with DUB fixed at 1.40.0. The release/manual gate
now pins DUB; the fast pair and portability policy remain separate. This
does not raise the public minimum or qualify every future revision.

Local 2026-12-08 source base `a8a834fc61de9e521d57fbc53424eddef38df309`: all six compilers
pass actual default unittest discovery, the existing positive/negative lifetime gate, and an ordinary release build.
18 checks pass; complete commands, source hashes and compiler/backend/DUB
identity are retained under `docs/qualification/compiler-dub-2026-12-08/`.
Only the workflow pin and this evidence change; production sources are
unchanged. Hosted fast checks and the manually dispatched full gate must
pass the exact PR head before integration. No main/tag/release promotion.

```sh
dub-dlang-baseline test --compiler=dmd-2.111.0 --force
dub-dlang-baseline build --compiler=ldc-1.43.0 --build=release --force
```
