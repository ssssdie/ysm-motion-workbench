# 帧匣 · Framecase Free

**在同一个机位，看清一招到底从哪帧开始不对。** 帧匣是一套面向 Blockbench 与 YSM 创作者的离线动作查看器、中文 Skill 和 12 个本地 MCP 工具。

[**下载免费版 v1.3.0**](https://github.com/ssssdie/ysm-motion-workbench/releases/download/v1.3.0/Framecase-Free-v1.3.0.zip)　·　[版本说明](https://github.com/ssssdie/ysm-motion-workbench/releases/tag/v1.3.0)　·　[使用许可](LICENSE.txt)

解压完整包，双击 **打开帧匣.html**。用浏览器就能旋转模型、放慢动作、拖动时间轴、点击复审标记。示例不需要登录、安装 Python 或启动游戏。

![同机位的两版落锤，第三列为第 29 帧](rook.png)

### 先看第 29 帧

两版都在 F32 落锤。看第三列，上排还在举锤，下排已经沉肩前倾。右臂约 81° 的转动被上排挤进了最后一帧。

1. 选「同帧对照」，切换正面和侧面，看两版重心移动的差别。
2. 选「落锤 · 僵硬稿」，点 F31–32 标记，逐帧检查接触前后。
3. 选「判定范围」，在 F32 将玩家右移 0.9 格，观察相交结果如何变化。

![按作者自定义规则绘制的正前方攻击示意](hitbox.png)

判定来自模型作者填写的规则，不能替代服务器结算。动作页不保存最近目录；自行导出的 HTML 包含所选模型和贴图，请按素材权限保管。

### 用自己的模型

下载 Release 内的 **Framecase-Free-v1.3.0.zip**，不要选 GitHub 自动打包的 Source code。仓库首页只存放说明和示例图，完整安装包包含脚本和 Skill。按包内 README 准备 Python 3.12 和依赖，在工具目录用 PowerShell 运行：

```powershell
$py = (Resolve-Path .\.venv\Scripts\python.exe).Path
& $py -I -B -X utf8 quickstart.py studio --model rook --out .\framecase
```

把 `--root` 指向自己的模型库，`--model` 换成库内的源目录名或 ZIP 文件名。主要支持未加密的 YSM spec 2、单张 PNG、逐面 UV 方块和数值线性动作。

可选联动 Blockbench，比较尚未保存的修改。制作新模型或动作时，Skill 会先调用助手已有的生图工具核看参考，无法生成时会先提醒；单纯复审不触发生图。帧匣本身不提供生成模型或额度。

### 使用许可

仅供个人学习、非商用创作和修改。禁止商业接单、转售及二次分发原版或改版。推荐时请分享此仓库链接。[完整许可](LICENSE.txt)

独立非官方辅助工具，不捆绑 Blockbench、第三方工具箱或游戏资源。
