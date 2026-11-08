# x1core — x1拼音输入法引擎核心

纯 Rust 实现的拼音输入法引擎核心：不依赖网络、不采集任何数据，用户学习数据只写本地。同一份核心经 C FFI 供 macOS（IMK / Swift）与 Windows（TSF / 服务进程）宿主链接。

- 项目主页：[x1pinyin.pages.dev](https://x1pinyin.pages.dev)
- 源码仓库：[xlaser/x1pinyinCore](https://github.com/xlaser/x1pinyinCore)（GPL-3.0）

## 特性速览

| 能力 | 说明 |
|---|---|
| 输入形态 | 全拼、简拼、混合简拼、双拼（8 套内置 + 自定义 JSON） |
| 整句引擎 | 音节图 DP 切分 + 分层候选排序（词频 / 用户行为 / 上下文关联逐层裁决） |
| 上下文学习 | bigram / trigram 三阶模型、自造词固化、绿词（整句）记忆、固定候选位 |
| 词性/语法排序 | 的/地/得语境裁决、同音词级上下文、整句语法模板；只参与排序，资产缺失自动降级 |
| 容错 | 键盘误触纠错、发音混淆、折叠输入、双拼双误触 |
| 存储 | SQLite 词库；用户数据与系统词库分表，支持双库分离布局 |

## 本 Wiki

- [[构建与运行]] —— 三平台构建、无种子自举、测试
- [[C-FFI-集成]] —— 头文件、最小示例、内存与线程契约
- [[词库]] —— 下载、放置、自制与审计（GPL 说明）
- [[双拼方案]] —— 8 套内置方案与自定义方案 JSON
- [[FAQ]] —— 常见问题

规范性文档在仓库内（随源码版本化）：

| 文档 | 内容 |
|---|---|
| [ARCHITECTURE.md](https://github.com/xlaser/x1pinyinCore/blob/main/ARCHITECTURE.md) | 架构：数据流、模块地图、关键设计 |
| [docs/DICT.md](https://github.com/xlaser/x1pinyinCore/blob/main/docs/DICT.md) | 词库数据卡：资产形态、来源口径、维护链 |
| [docs/GLOSSARY.md](https://github.com/xlaser/x1pinyinCore/blob/main/docs/GLOSSARY.md) | 词汇表：绿/白/紫/橙词等待解释术语 |
| [docs/PRIVACY.md](https://github.com/xlaser/x1pinyinCore/blob/main/docs/PRIVACY.md) | 隐私：本地明文存储清单与清除方式 |
| [CHANGELOG.md](https://github.com/xlaser/x1pinyinCore/blob/main/CHANGELOG.md) | 版本更新日志 |
