# vivo Y33e (PD2166 / MT6833) · GitHub Actions `macos-26` XNU 8796.141.3 构建器

本仓库**不包含任何 Apple 系统文件、IPSW、厂商固件或私密信息**，风格与 `yoga-x1e-mac-builder` 一致：在免费公开库的 `macos-26`（Apple Silicon + Xcode 26.6）Runner 上，使用 `--skip-prelink` 编译纯开源的 **XNU `8796.141.3`（iOS 16.7.16 / `20H392`）** 内核与 PD2166 Apple 格式 ADT（不启用 MT6768 的 `MaliG52` / `FocalTech` / `mt6768-power`）。

构建产物下载回本机 WSL2 后，直接用本地已校验好的 `~/unixnu-pd2166/ipsw/extracted/kernelcache.release.iphone10b` 在离线环境执行 `emit-prelink-merlinx.py` 合成可启动内核。

## 1. 推送并触发构建

在 GitHub 新建一个 **Public** 仓库（例如 `0xLin811/pd2166-mac-builder`），然后：

```bash
cd /mnt/d/macos/pd2166-mac-builder
git init -b main
git add .
git commit -m "Add macos-26 workflow for PD2166 XNU 8796.141.3"
git remote add origin https://github.com/0xLin811/pd2166-mac-builder.git
git push -u origin main
```

进入仓库 → **Actions** → **Build PD2166 XNU 8796.141.3 (macos-26)** → **Run workflow**。

## 2. 下载 Artifact 到 WSL

下载 `pd2166-xnu-8796-<run_id>.zip`，解压到 `~/unixnu-pd2166/xnu-artifact/`，校验：

```bash
cd ~/unixnu-pd2166/xnu-artifact
sha256sum -c SHA256SUMS
```
