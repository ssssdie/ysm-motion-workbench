# YSM Motion Workbench · 动作工作台

**在 Blockbench 里改动作，用同一机位看改前和改后。** 中文 Skill + 11 个本地 MCP 工具，附原创示例和逐帧判定图。先跑示例，不需要打开 Minecraft。

[**下载 v1.0.0 完整包**](https://github.com/ssssdie/ysm-motion-workbench/releases/download/v1.0.0/ysm-motion-workbench-v1.0.0.zip)　·　[看 8 秒动作对比](https://github.com/ssssdie/ysm-motion-workbench/releases/download/v1.0.0/rook-motion.mp4)　·　[使用许可](LICENSE.txt)

![同一锤击在落地前三帧的姿势对比](rook.png)

两版锤击都长 1.2 秒，都在第 32 帧落地。左侧把右臂约 81° 的转动挤进最后一帧，右侧在第 29 帧就已经沉肩送锤。只看落点，很难找出这三帧里的区别。

## 能查什么

- **改稿前后**：读已导出的源包，也能接入 Blockbench 活动稿，比较还没保存的改动。
- **动作节奏**：定位突然折返、短促跳变、同起同停和循环接缝。先原速看意图，再慢放定位，改完回到原速看接续。
- **接触与站位**：跟踪脚底、握点和武器端点。按自定义规则，比较攻击窗内外的角色箱、玩家箱和攻击区。
- **玩家动作**：用中文查询源包已有的行走、跳跃、举盾等动作，不附带游戏原版动作库。

![第 32 帧的碰撞箱与自定义攻击区](hitbox.png)

灰色是姿势剪影，红色是本帧激活的攻击区，薄荷绿是玩家箱。相交结果依据作者填写的规则，不是服务器伤害判定。

## 三步看效果

1. 在 [Releases](https://github.com/ssssdie/ysm-motion-workbench/releases/tag/v1.0.0) 下载 **`ysm-motion-workbench-v1.0.0.zip`**。完整代码、Skill 和示例都在这个附件里，请不要选 GitHub 自动生成的 Source code 压缩包。
2. 解压后，若要安装 Skill，先把整个 `ysm-motion-workbench` 文件夹放入用户主目录的 `.agents/skills/`。只用 MCP 则放在任意固定目录。安装 Python 3.12，在解压出的工作台文件夹中打开 PowerShell。
3. 运行以下命令，查看 `rook-demo` 里的 `compare.png`、`hitbox.png` 和 `dodge.png`。

```powershell
py -3.12 -m venv .venv
$py = (Resolve-Path .\.venv\Scripts\python.exe).Path
& $py -m pip install -r requirements.txt
& $py -I -B -X utf8 quickstart.py demo
```

包内 README 另有客户端配置和 YSM 工具箱 Web 定帧说明。默认只读模型目录；`--live` 额外只读编辑器当前稿，`--blockbench` 才会接入含写权限的原生工具。离线预览主要面向 YSM spec 2、单张 PNG、逐面 UV 方块和数值线性动画。

## 授权

允许个人学习和非商用修改，**禁止二次分发原版和改版**。推荐给朋友请直接分享本仓库链接。详见 [LICENSE.txt](LICENSE.txt)。

非官方辅助工具，不捆绑 Blockbench、YSM 工具箱或 Minecraft 游戏资源。
