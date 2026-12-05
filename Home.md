# ArchivePasswordTestTool Wiki

**用 7-Zip 引擎从密码字典里批量试出加密压缩包的密码。**

支持 7z / Zip / RAR4 / RAR5，含分卷、自解压（SFX）、header 加密；自带 7-Zip 引擎，下载单个 exe 即可用；
对 RAR4 与 ZipCrypto 有 1–2 个数量级的快速判错加速。

## 快速开始

```text
ArchivePasswordTestTool.exe -D <字典文件> -F <压缩包文件>
```

没有参数直接双击启动时进入交互模式：把密码字典与压缩包拖进窗口即可开始，无需回车。

## 指南

| 页面 | 内容 |
| --- | --- |
| [安装与使用](安装与使用) | 下载、依赖、交互模式、完整参数表、环境变量 |
| [支持的格式](支持的格式) | 7z / Zip / RAR4 / RAR5、分卷命名规则、SFX、header 加密 |
| [快速判错的原理与边界](快速判错的原理与边界) | 为什么 RAR4 能快 1000 倍、ZipCrypto 能快 40 万倍，以及它在什么情况下会漏 |
| [在线共享与防伪](在线共享与防伪) | 验证材料索引、4 GiB 内存硬工作量证明、为什么伪造不了 |
| [常见问题](常见问题) | 速度、内存、慢包预警、结果文件、语言切换 |

## 仓库文档

- [README](https://github.com/dawn-lc/ArchivePasswordTestTool/blob/master/README.md) —— 功能全览
- [开发文档](https://github.com/dawn-lc/ArchivePasswordTestTool/blob/master/docs/DEVELOPMENT.md) —— 构建、测试、架构
- [在线共享防伪机制](https://github.com/dawn-lc/ArchivePasswordTestTool/blob/master/docs/ONLINE-SHARE-PROOF.md) —— 字节级协议与验算依据
- [更新记录](https://github.com/dawn-lc/ArchivePasswordTestTool/releases)
