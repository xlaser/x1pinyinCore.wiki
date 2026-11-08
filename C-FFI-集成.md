# C FFI 集成

全部引擎能力经 `extern "C"` 导出。头文件已入库：[`x1core/include/x1core_ffi.h`](https://github.com/xlaser/x1pinyinCore/blob/main/x1core/include/x1core_ffi.h)（cbindgen 生成，重新生成方式见文件头注释）。

## 最小示例

创建 → 查询 → 上屏学习 → 释放（完整代码见 [`examples/minimal.c`](https://github.com/xlaser/x1pinyinCore/blob/main/examples/minimal.c)）：

```c
#include "x1core_ffi.h"

X1Engine *e = x1_engine_new();
char *json = x1_engine_process(e, "nihao");  /* 候选 JSON，用毕 x1_string_free */
x1_engine_commit(e, "你好");                  /* 上屏学习，立即生效 */
x1_engine_free(e);
```

链接方式（Linux 示例，直接链 staticlib 归档）：

```sh
cc -I x1core/include examples/minimal.c -o minimal \
   target/release/libx1core.a -lpthread -ldl -lm
```

注意：`-lx1core` 会优先命中 cdylib 的动态库产物；要静态集成请按归档路径直接链接。

## 两条核心契约

**内存**

- `x1_engine_process` 等返回的字符串必须用 `x1_string_free` 释放；
- 引擎指针用 `x1_engine_free` 释放一次；
- `x1_engine_version` 返回静态串，不得释放。

**线程**

Engine 非线程安全（内部含 `RefCell` 缓存与 SQLite 连接）。同一实例的全部调用必须在同一线程串行执行（输入法主线程 / 单线程事件循环）。跨线程使用需要宿主自行排队。

更多细节见头文件头注释与仓库 `src/ffi/` 模块文档。

## 双拼与偏好

双拼方案（含自定义 JSON）与各偏好开关都有对应 FFI 入口，见 [[双拼方案]] 与头文件内分组注释。
