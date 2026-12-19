<div align="center">

# Veloria · 轻译

**在原文旁边读译文。** 在 Word、PDF 或网页中划选英文，点击头像，即可查看中文译文。

[**下载 Windows x64 便携版 · 3.6**](https://github.com/yaole380-a11y/Veloria/releases/download/v3.6/Veloria-3.6-Windows-x64.zip)　·　[版本说明](https://github.com/yaole380-a11y/Veloria/releases/latest)　·　[反馈问题](https://github.com/yaole380-a11y/Veloria/issues)

<img src="media/translate.png" width="540" alt="轻译在线翻译浮窗，展示图书馆借阅说明的中文译文和丰川祥子插画">

英语 → 简体中文　 ·　 在线流式翻译　 ·　 本机离线翻译

</div>

**[添加新角色](CHARACTERS.md)**　·　[下载独立角色工坊](https://github.com/yaole380-a11y/Veloria/releases/download/v3.6/VeloriaMaker-1.0-Windows-x64.zip)　·　[试用小橘角色包](https://github.com/yaole380-a11y/Veloria/releases/download/v3.6/Veloria-Mikan.veloria)

## 第一次使用

1. **下载并解压**　下载上方约 295 MiB 的 `Veloria-3.6-Windows-x64.zip`，将整个压缩包解压到可写文件夹。请保留 `engine`、`src` 和术语表。无需另装 Python，也无需安装 Word 或浏览器插件。
2. **启动轻译**　双击 `Veloria.exe`。在 Windows 任务栏右下角找到粉色头像，若没看到，点向上箭头展开隐藏图标。点头像打开托盘面板，选「试译示例」即可体验。
3. **划选一段英文**　左击选区旁的小头像，译文会逐段显示。点图钉或按 <kbd>Ctrl + P</kbd> 保留浮窗。

> [!IMPORTANT]
> 首次启动默认使用 **B 站在线**。点击翻译后，待译文字会发送给 B 站 Index-Translate。阅读私密文档前，请在托盘选择 **本机离线**，也可在点击翻译前右击选区旁的小头像切换。离线模式使用随包提供的 OPUS-MT 模型。

## 把浮窗留在手边

<div align="center">
  <img src="media/tray.png" width="46%" alt="轻译托盘面板，包含在线与离线切换、剪贴板翻译和阅读设置">
  &nbsp;&nbsp;
  <img src="media/characters.png" width="35%" alt="随机角色面板，可多选轮换或只看一位">
</div>

| 阅读时想做什么 | 操作 |
| --- | --- |
| 临时看一眼原文 | 译完后点击浮窗，按住空格看原文，松开回到译文 |
| 对照长段落 | 点「原文」或「译文」切换，两边分别记住滚动位置 |
| 复制双语内容 | 按住 <kbd>Shift</kbd> 点复制图标，单击则只复制译文 |
| 调整字号 | 鼠标停在浮窗上，按住 <kbd>Ctrl</kbd> 滚动滚轮 |
| 移动或关闭浮窗 | 拖动插画或空白处移动，按 <kbd>Esc</kbd> 关闭 |

## 换个阅读伙伴

<div align="center">
  <img src="media/yui.gif" width="21%" alt="由比滨结衣，呀哈喽">
  <img src="media/yukino.gif" width="21%" alt="雪之下雪乃，被发现了">
  <img src="media/hachiman.gif" width="21%" alt="比企谷八幡，先喝一口">
  <img src="media/frieren.gif" width="21%" alt="芙莉莲，就看一眼">
</div>

在托盘的「随机角色」里选一位常驻，或让喜欢的角色轮流出现。内置 **15 位角色、90 张立绘和 45 段动作**。浮窗边框和底栏会随角色换色。

这里的 GIF 循环演示。实际使用时，每次开始翻译只播放一次。单击人物换动作，按住 <kbd>Ctrl</kbd> 单击重播。喜欢安静阅读，可以在「人物动作」中关闭自动播放。

## 添加自己的角色

<div align="center">
  <img src="media/fox-1.gif" width="145" alt="小橘挥爪">
  <img src="media/fox-2.gif" width="145" alt="小橘打盹">
  <img src="media/fox-3.gif" width="145" alt="小橘摘星">
</div>

**用现成角色**　点托盘头像 →「导入角色包」，选一个 `.veloria` 文件。3.6 便携包里的「示例角色」文件夹已附小橘，导入后下次翻译就能看到它。点「随机角色」可重新选择多位伙伴。

**自己做角色**　打开独立的角色工坊，把一张三行六列的连续动作图拖进去，预览后点一次就能得到角色包和三个 GIF。合成在本机完成。工坊中有可复制的 AI 画图提示词，下载包也附有示例图。

[查看图文教程和提示词 →](CHARACTERS.md)

## 常见问题

<details>
<summary>下载后找不到 Veloria.exe？</summary>

请在 [Releases](https://github.com/yaole380-a11y/Veloria/releases/latest) 的 Assets 中选择文件名含 `Windows-x64` 的 ZIP。GitHub 自动生成的 Source code 归档和「Code → Download ZIP」仅包含仓库文件。程序未签名，可用发布页列出的 SHA-256 核对下载包。

</details>

<details>
<summary>选中文字后没有出现头像？</summary>

检查托盘里是否暂停了划译。扫描件需要先做 OCR。遇到无法直接取词的阅读器，可以手动复制英文，再点托盘的「翻译剪贴板」。兼容取词可能使用系统剪贴板，在「阅读设置」里可关闭。

</details>

<details>
<summary>在线服务繁忙，或想自己调整专业译法？</summary>

点击浮窗左下角的「B站」切换到离线模式。离线术语表可以在「阅读设置」里打开，每行用 Tab 分隔原译法和希望使用的译法。重要数字、单位及术语请对照原文核实。

</details>

---

Veloria 是非官方同人工具，部分素材使用 AI 辅助制作。角色相关权利归各自权利人所有。在线服务使用 [Index-Translate](https://github.com/bilibili/Index-Translate)，离线模型来自 Argos Translate 英中模型 1.9（OPUS-MT，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)）。详细来源和许可见便携包内的 `NOTICE`。提交反馈时，请隐去个人信息和文档原文。

