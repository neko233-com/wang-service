# wang-service

适用于 [Wang](https://github.com/neko233-com/wang-mig) 的可信服务库，使用源码解释器的 Service 原语。启动方式为 `wang run --service tests/Smoke.wang`。只对可信源码启用该权限。1.0.7 原始发行包没有此开关，使用包含该功能的 main 源码构建。

提供文件路径边界检查、目录迭代与监听、进程超时、环境读取、共享状态、密钥派生等原语的 Wang 封装。ResolveWithin 需要使用规范化根目录并拒绝跨目录与链接跳转，Run 使用程序和独立参数数组，不经 shell。

原语失败返回 JSON null，布尔接口失败返回 false。只在 VM 服务模式启用，不使用 Wang FFI。

## Current canonical source / 当前规范源码

Use the PascalCase code-visible alias `Service`; Git distribution identity remains `wang-service`. The explicit trusted source VM mode is required; it is not a sandbox for untrusted code. CWANG=0 Mac primary development compiler b7c9c8a64b3e: strict ownership clean (36 functions, and smoke 37); existing isolated Smoke actual success, ordinary run without --service rejected E_MODULE_DENIED. Only synthetic in-process state, invalid process request, own manifest path and JSON tested; no credentials, external processes, WBC/native or production service claim.
