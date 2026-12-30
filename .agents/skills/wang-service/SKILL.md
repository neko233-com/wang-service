---
name: wang-service
description: "Use explicit trusted source VM service wrapper primitives and bounded synthetic validation."
---

# wang-service

- Distribution `wang-service`, version `0.1.0`, entry `src/Lib.wang`; source revision `2ae16624488913f0f0306e9b67627c0f94f4a29b`. For new consumers use dependency key `Service` and `import Service;`. Verify exact Git pin; do not update existing locks silently.
- Read the actual exported functions and README before use. `ResolveWithin` requires a canonical root and rejects unsafe relative syntax and noncanonical results; it is not race-free filesystem custody. `Run` takes a program and JSON argument array, not an arbitrary shell string.
- Trusted source VM only: explicit `wang run --service` enables OS/process/environment/secret primitives. Never treat this mode as isolation for untrusted code. Do not grant it implicitly, read real credentials or use actual user paths for tests.
- Validate with explicit CWANG=0 `wang check . --ownership`, `wang check tests/Smoke.wang --ownership`, `wang run --service tests/Smoke.wang` in the owned synthetic checkout. The same ordinary run must refuse E_MODULE_DENIED. Actual current Mac primary compiler b7c9c8a64b3e passed both strict checks and one existing smoke; no native/WBC/platform or production host-service qualification.
