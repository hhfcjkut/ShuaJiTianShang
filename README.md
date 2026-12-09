# 刷机天山 · ShuaJiTianShang

一个**临时 root 获取工具**。核心思路：把预编译好的内核漏洞载荷推到手机上，借 Shizuku 的 shell 身份跑起来，拿到 root 后按你的选择交接给 KernelSU（或只做一次性临时权限），最后能一键清理干净。

> 安卓内核漏洞利用，本质是往内核内存里写数据。**跑之前先备份、先读懂说明**，写歪了就是重启，最坏要接电脑刷回原厂镜像。

---

## 下载

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| [ShuaJiTianShang-v1.3.apk](ShuaJiTianShang-v1.3.apk) | 2.4 MB | 主程序，载荷全部内置 |
| [使用说明.md](使用说明.md) | — | 从装到跑完清理的完整流程 |

SHA-256 校验：

```
57a1c99a7b8a759c36cfc1400addf6deef7f4e610513cbc737ff5ff69f81fca4  ShuaJiTianShang-v1.3.apk
```

```bash
# Windows
certutil -hashfile ShuaJiTianShang-v1.3.apk SHA256
# Linux / macOS
shasum -a 256 ShuaJiTianShang-v1.3.apk
```

APK 信息：包名 `com.tianshan.flash` · 版本 1.3 (4) · minSdk 24 · targetSdk 32 · compileSdk 33

---

## 它能做什么

- **临时 root**：一次开机内拿到 root（uid 0），重启即消失，不落任何持久化改动
- **交接 KernelSU**：拿到 root 后把 KernelSU 的用户态（`ksud`、模块、metamodule 挂载点）部署到 `/data/adb/ksu`，管理器装上就能用
- **安全模式**：一键给所有 KernelSU / Magisk 模块打 `disable` 标记，防止某个模块把开机搞挂
- **清理**：把工具推上去的载荷、KernelSU 用户态、被禁用的模块标记全部还原或删除
- **自带校准**：可以手动指定 `boot.img`，从里面解符号表，让载荷适配不在内置列表里的机型

## 它不能做什么

- 不负责解锁 Bootloader。解锁会清空数据，这工具管不了，也不需要它管
- 不改分区、不刷第三方 ROM、不做救砖
- 不保证任何机型可用：载荷是按内核版本编的，`uname -r` 对不上要么拒绝运行，要么必须显式开 `IC_ALLOW_ANY_KERNEL=1` 硬跑（硬跑大概率失败，小概率把内核写坏）

---

## 工作原理

```
Shizuku（shell 身份 uid 2000, u:r:shell:s0）
   └── run_core.sh            # 报告设备/内核/memtotal，选模式，起载荷
         └── 内嵌载荷         # kmem trace oracle → cred 泄漏 → UAF 布置（带回读校验和重试）
               └── uid+gid 清零 → setuid(0) → 证明用 shell
                     └── ksu_handoff.sh（选了管理器时）
                           └── /data/adb/ksu/bin/ksud + 模块 + metamodule
```

包内载荷（`assets/payload/`，运行时解到 `/data/local/tmp/tianshan/`）：

| 文件 | 大小 | 作用 |
| --- | --- | --- |
| `ictimer` | 2.4 MB | 主载荷，内嵌一个内核 profile，负责整条利用链 |
| `ek-fam-5.10` | 462 KB | 5.10 内核族（android12-5.10）变体 |
| `ek-fam-5.15` | 462 KB | 5.15 内核族（android13-5.15）变体 |
| `ek-fam-6.1` | 462 KB | 6.1 内核族（android14-6.1）变体 |
| `ek-uid0` | 442 KB | 收尾提权助手 |
| `athens` | 1.0 MB | 辅助 ELF，随主载荷调度 |
| `run_core.sh` | 1.9 KB | 启动器：报身份、选模式、转发日志到 App 与 `/sdcard/Download` |
| `ksu_handoff.sh` | 11 KB | KernelSU 交接：建 `bin/`、按 `uname -r` 推 KMI、装管理器、处理 safe mode |
| `safemode.sh` | 1.7 KB | 给所有模块打/撤 `disable` 标记，清单存 `/data/adb/ksu/ic-disabled-modules.txt` |
| `cleanup.sh` | 3.4 KB | 删 `/data/adb/ksu`、`/data/adb/ksud`、`modules*`、`metamodule`、`kpm`、`/metadata/ksu` |

载荷会先校验 `uname -r` 与自身 profile 是否匹配，并对 KASLR slide 做合理性检查，不合理就拒绝写入 —— 这一步是防止「往错的内核地址写数据」的最后一道闸。

---

## 使用流程

程序分四个界面，按顺序走：

1. **免责声明**（`DisclaimerActivity`，唯一 export 的入口）— 必须勾选两项确认才能往下
2. **准备 / Boot**（`BootActivity`）— 确认三件事：备份、电脑、原厂镜像；然后选择走「临时 root」还是「交接 KernelSU」
3. **主界面**（`MainActivity`）— 显示设备 / 内核 / 状态，四个入口：开始刷临时、校准 boot.img、安全模式、清理
4. **运行 / 校准**（`RunActivity` / `CalibActivity`）— 实时日志（等宽字体滚动），可下载或指定 `boot.img` 解符号

详细步骤见 [使用说明.md](使用说明.md)。

---

## 环境要求

| 项目 | 要求 |
| --- | --- |
| 手机 | Android 8.0 以上（minSdk 24），内核 5.10 / 5.15 / 6.1 命中率最高 |
| Shizuku | **必须**装好并授权本应用（载荷以 shell 身份起，不依赖已有 root） |
| 存储权限 | 读写外部存储（`MANAGE_EXTERNAL_STORAGE`），日志和 `boot.img` 要用 |
| 电池 | 跑之前插电、别锁屏，整个过程别让系统杀掉进程 |
| 备份 | 解锁会清空数据；刷之前把重要东西备走 |

> 没有 root 也能用 —— 这正是它的意义。但**没有 Shizuku 就完全跑不起来**，因为载荷需要一个 shell 身份才能落地。

---

## 已知限制

1. **一个漏洞一次开机只能用一次**：失败后再跑必然失败，还会留下杀不掉的进程，只能重启再来
2. **临时 root 重启即失效**，交接 KernelSU 才会留在系统里
3. **内核版本必须对得上**：内置载荷只覆盖 5.10 / 5.15 / 6.1 三族，其它内核要自己给 `boot.img` 做校准，或者硬开 `IC_ALLOW_ANY_KERNEL=1`（不推荐）
4. **清理不掉内核里已加载的模块**：只能靠重启卸载，`cleanup.sh` 会明确告诉你这一点
5. **SELinux 仍是 enforcing**：拿到的是 `u:r:shell:s0` 下的 uid 0，能力集不全；要完整 root 必须走 KernelSU 交接

---

## 风险提示

- 这是**内核漏洞利用**，不是刷机包，不会替你做任何分区操作，但写内核内存本身有风险
- 写入失败通常表现为：进程卡住 → 黑屏 → 自己重启。重启后数据一般还在
- 最坏情况需要接电脑，用原厂镜像救回来 —— **跑之前手边得有这个镜像**
- 别在主力机上第一次试

---

## 目录结构

```
.
├── ShuaJiTianShang-v1.3.apk   主程序（2.4 MB，载荷全部内置）
├── SHA256.txt                 校验和
├── 使用说明.md                 从安装到清理的完整流程
├── README.md                  本文件
└── LICENSE                    使用条款
```

---

## 免责声明

> 仅供**个人设备的技术研究与学习**。请只在自己的手机上使用。
>
> 内核漏洞利用可能造成设备无法开机、数据丢失。使用产生的一切后果由使用者自行承担。
>
> 禁止用于任何非本人设备的提权、代刷、转售或二次分发。
