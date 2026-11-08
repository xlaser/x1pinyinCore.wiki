# FAQ

**不下载完整词库能用吗？**

能。引擎内置小型单字表（约 3000 条），构建、运行、纯逻辑测试都不需要完整种子；只是词条覆盖和词频排序有限。开发环境自举见 [[构建与运行]]。

**依赖网络吗？采集数据吗？**

不。引擎零网络、零采集，所有学习数据只写本地 SQLite。本地明文存储清单与清除方式见 [docs/PRIVACY.md](https://github.com/xlaser/x1pinyinCore/blob/main/docs/PRIVACY.md)。

**闭源集成 / 商业授权可以吗？**

仓库与词库均为 GPL-3.0：衍生作品（含链接、编译或包含本源码的软件）必须以 GPL-3.0 开源。作者对自有贡献保留再许可权利，闭源集成或商业授权请联系作者（条款见 README「许可」与 [CONTRIBUTING.md](https://github.com/xlaser/x1pinyinCore/blob/main/CONTRIBUTING.md)）。

**测试里"绿词 / 白词 / 紫词 / 橙词"是什么？**

候选着色体系的领域术语：绿词 = 整句/自组词候选；紫词 = 长词延展猜测；橙词 = 纠错候选；白词 = 普通词条。完整速查见 [docs/GLOSSARY.md](https://github.com/xlaser/x1pinyinCore/blob/main/docs/GLOSSARY.md)。

**支持哪些平台？**

引擎本体平台无关（CI 在 Linux / macOS / Windows 三平台验证），经 C FFI 供各端宿主链接；macOS 侧为 IMK / Swift 宿主，Windows 侧为 TSF / 服务进程宿主。

**词性/语法排序是什么？依赖额外文件吗？**

新版种子自带的词性与搭配统计（的/地/得语境裁决、在/再类同音词上下文、整句语法模板），只参与排序、不参与候选生成。缺侧表或缺可选的 `x1grammar.bin` 时自动降级，其余功能不受影响。

**修改词库后要做什么？**

词库是明文 SQLite，可直接编辑；改外部数据后需要用 `freq_rebuild --hash-only` 更新内容哈希。详见 [[词库]] 与 [docs/DICT.md](https://github.com/xlaser/x1pinyinCore/blob/main/docs/DICT.md)。
