# 新版兼容与下载 · 2026.11.30

> **《影之刃零》新版 Steam build 26936481 已完成适配。**
> 新版在 **[PhantomHappyBoy](https://github.com/Jenny-tuiling/PhantomHappyBoy)** 发布，本地四人生成、移动、镜头和攻击独立控制已实测通过；同时保留旧 build 26367565 支持。

### [下载新版完整包（源码＋程序＋依赖＋既有补丁）](https://github.com/Jenny-tuiling/PhantomHappyBoy/archive/refs/heads/main.zip)

[完整版本说明与验证范围](https://github.com/Jenny-tuiling/PhantomHappyBoy/blob/main/docs/UPDATE-2026.11.30.md) · [新版安装指南](https://github.com/Jenny-tuiling/PhantomHappyBoy/blob/main/INSTALL.md) · [新版 AI 安装指引](https://github.com/Jenny-tuiling/PhantomHappyBoy/blob/main/AGENTS.md)

本次保留手柄绑定、校准、重连和已有补丁，包含单人输入隔离及单人无敌＋10倍伤害开关修复。AI完整流程、死亡／切图及1.7.3回退底座在新游戏版本中尚未全部复测，详见版本说明。

**新版完整解压后运行 Install.cmd，无需另下1.7.3、无需编译或GPT。** 新版仓库的 Code → Download ZIP 就是完整包。本仓库的旧 Release 附件没有被替换，不能把它当作新游戏适配版；本仓库的源码 ZIP 也不是新版安装包。

基于并感谢 [yhsharaf/PhantomPact v1.7.3](https://github.com/yhsharaf/PhantomPact)。`1.7.3` 是模组底座版本，`26936481` 是游戏 Steam build。

---

## 以下是2026.11.25旧版档案，仅供旧游戏回退参考

**新版安装请使用上面的链接；以下附件、哈希与安装步骤仅对应旧版。**

# 给 AI 助手的安装指令（直接复制这段）

> 本文件是给「让 AI 帮我装这个 mod」时用的粘贴模板。目的是避免 AI 去 clone 仓库、
> 跑上游 `tools/` 脚本，或者从上游 Phantom Pact 的 1.7.5 装错版本。

---

请按下面执行，**不要做清单以外的事**：

1. 只下载这一个文件（不要 `git clone`，不要用 GitHub 的 Download ZIP）：

   ```
   https://github.com/Jenny-tuiling/PhantomPact/releases/download/cn-2026.11.25-clean/PBZ-KidsCoop-4P-2026.11.25-clean.zip
   ```

2. 校验大小与 SHA256（不匹配就停下来，不要继续）：

   ```
   大小     20,410,963 字节
   SHA256   587042642b5105d97f7a20b1a69b67c4a011311ebce414cbda5220dce13c2700
   ```

   PowerShell：`Get-FileHash .\PBZ-KidsCoop-4P-2026.11.25-clean.zip -Algorithm SHA256`
   Linux/macOS：`sha256sum PBZ-KidsCoop-4P-2026.11.25-clean.zip`

3. 解压到一个普通文件夹（不要解压进游戏目录，不要在压缩包里运行）。

4. 确认游戏根目录：包含 `platform` 和 `ProjectPBZ`，并且 `platform\steam\PBZ.exe` 存在。
   游戏必须是 Steam **build 26367565**（安装器会自己校验 `PBZ.exe` 的 SHA256）。

5. 退出游戏与所有设置页后，在该文件夹运行：

   ```
   Install.cmd        （或在 PowerShell 里：powershell -ExecutionPolicy Bypass -File .\Install.ps1）
   ```

   按提示选择游戏根目录。看到「安装完成」即可。

6. 安装完成后，桌面会出现「小朋友快乐玩mod - 多人设备设置」快捷方式。

## 绝对不要做的事

- ❌ `git clone` 本仓库，或下载 GitHub 的 "Download ZIP"（那是源码，不是安装包）
- ❌ 运行仓库里 `tools/` 下的任何 `.ps1`（那是上游 Phantom Pact 的开发脚本，装不全）
- ❌ 从 `yhsharaf/PhantomPact` 或 Nexus 装 1.7.4 / 1.7.5 —— 本包基点是 **1.7.3**，混装会坏
- ❌ 在已有其它版本多人模组的机器上直接覆盖安装（先按原包方式卸载）
- ❌ 修改 `payload\` 里的任何文件后再安装（安装器会校验 649 个文件的 SHA256）

## 装完之后

- 打开桌面快捷方式 → 勾选「开启多人」→ 选 2/3/4 人 → 各玩家按手柄 A 加入 → 选皮肤 → 启动
- 显示器先在 Windows 设置成「扩展显示」
- 出问题先看：`platform\steam\ue4ss\Mods\PBZCoop\local_base_error.txt` 与 `ue4ss\UE4SS.log`
- 卸载：双击同一文件夹里的 `Uninstall.cmd`，选同一个游戏根目录
