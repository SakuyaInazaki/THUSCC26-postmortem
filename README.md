# THUSCC26-postmortem

THUSCC26 赛后复盘与答辩材料的私有存档。大文件放在 GitHub Release 附件里（普通 git 文件单个不能超过 100 MiB，Release 附件可到 2 GiB）。

## 1. 四题会话记录与工作区整理（2026-12-05）

- **Release**：`workspace-20261205`
- **文件**：`thuscc26-workspace-20261205.tar.gz`（318607360 字节，约 318 MB，解压后约 966 MB）
- **SHA-256**：`53998649b4f2cc19030f9f9709a320df51a4942fe1e60aca41b0ce3b89cf6f6f`

```bash
gh release download workspace-20261205 -R SakuyaInazaki/THUSCC26-postmortem -p thuscc26-workspace-20261205.tar.gz
shasum -a 256 thuscc26-workspace-20261205.tar.gz
tar xzf thuscc26-workspace-20261205.tar.gz      # 解出 workspace/
```

内容：WRF、SuperMSA、SuperJUNO、SuperShip 四个文件夹 + 公共资料。每题含 会话记录/（Claude Code 与 agy 会话的可读 Markdown，已去掉用户发言，口令已隐去）、工作区-mini/、工作区-Mac/、最终提交/、代码仓库/（git bundle 或补丁）。详见包内 README.md 和各题「说明.md」。

注意：包内「公共资料/CPU集群登录说明(1).pdf」第 1 页有共用 VPN 账号密码，会话记录含集群地址等比赛内部信息。仓库不要改成公开。

## 2. msa-prefinal.zip（SuperMSA 初赛资料，原仓库 msa-prefinal）

- **Release**：`v1`
- **文件**：`msa-prefinal.zip`（1,790,097,264 字节，约 1.67 GiB）
- **SHA-256**：`f19ae0ff4a6eccc018e1933cadc4b971232bd916ac15d486ca7a30b2c72a8818`

```bash
gh release download v1 -R SakuyaInazaki/THUSCC26-postmortem -p msa-prefinal.zip
shasum -a 256 msa-prefinal.zip
```
