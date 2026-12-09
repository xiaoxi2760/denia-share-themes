# 达妮娅分享主题库

这是 [希望解析器（AstrBot）](https://github.com/xiaoxi2760/astrbot_plugin_denia_share) 与 [希望解析器（MaiBot）](https://github.com/xiaoxi2760/maibot-lily-parser) 的角色主题仓库。安装主题后，插件的管理页面和聊天中发出的分享卡片都会换成对应的样式。

## ✨ 卡片预览

点击下方卡片，可以打开对应的《鸣潮》角色官方 PV：

| 🍰 达妮娅的泡泡工坊 | 🍇 莉莉的梦境花园 |
| :---: | :---: |
| <a href="https://www.bilibili.com/video/BV19ULu6sE9H/"><img src="docs/images/denia-pv-standard.png" height="420" alt="达妮娅《人类伪装指南》标准卡"></a> | <a href="https://www.bilibili.com/video/BV1VmW46bEfC/"><img src="docs/images/lily-pv-standard.png" height="420" alt="莉莉《忘记恐惧》白纱标准卡"></a> |
| <a href="https://www.bilibili.com/video/BV19ULu6sE9H/"><img src="docs/images/denia-pv-dark.png" height="420" alt="黑色达妮娅的星环与虚质方块"></a> | <a href="https://www.bilibili.com/video/BV1VmW46bEfC/"><img src="docs/images/lily-pv-dark.png" height="420" alt="莉莉《忘记恐惧》黑纱标准卡"></a> |

## 🎨 主题简介

- **🍰 达妮娅的泡泡工坊**：取材自达妮娅的双形态设定。浅色样式带有泡泡与法杖元素，切换到深色样式则会呈现黑色达妮娅的星环与虚质方块；可在「卡片工坊」中边修改参数边查看等高预览。
- **🍇 莉莉的梦境花园**：白纱样式下，莉莉在温室里写手记；切换到黑纱样式，就能看见她在月光下举起香水瓶。除了「卡片装帧」与两幅温室主题插画，页面中还收录了四篇按莉莉角色档案和语音整理的「调香手记」（均标注出处）。
  - 界面截图：[白纱调香台](docs/images/lily-webui-day.webp) · [黑纱调香台](docs/images/lily-webui-night.webp) · [手机界面](docs/images/lily-webui-mobile-day.webp) · [调香手记](docs/images/lily-webui-journal.webp)

## 🚀 安装方法

安装前，请先装好 [希望解析器（AstrBot）](https://github.com/xiaoxi2760/astrbot_plugin_denia_share) 或 [希望解析器（MaiBot）](https://github.com/xiaoxi2760/maibot-lily-parser)。

1. **获取主题包**：在 [主题发布页](https://github.com/xiaoxi2760/denia-share-themes/releases/latest) 下载对应角色的 `.zip` 文件（无需解压）。
2. **导入插件**：打开希望解析器的管理页面，进入「配置 → 自设 WebUI」，选中下载好的 `.zip` 文件并点击「导入安装包」（也可直接填写主题包的 HTTPS 下载地址安装）。
3. **切换样式**：在「界面设置 → WebUI 样式」中选择刚安装的主题，点击保存即可。

<details>
<summary>🛠️ 从源码构建主题包（可选）</summary>

如果需要自行修改或从源码打包（需电脑已安装 Python）：

1. 点击本仓库页面右上角的 **Code → Download ZIP** 下载源码并解压。
2. 在解压后的文件夹内打开终端，按需输入以下命令：

| 目标主题 | 构建命令 |
| --- | --- |
| 达妮娅的泡泡工坊 | `python build.py denia` |
| 莉莉的梦境花园 | `python build.py lily` |

3. 命令执行完成后，打开 `dist` 文件夹，其中以 `.zip` 结尾的文件即为构建好的主题包。
</details>

## 💡 调整卡片与恢复默认

- **修改卡片外观**：在达妮娅主题打开「卡片工坊」，或在莉莉主题打开「卡片装帧」，选好排版和深浅配色（如白纱或黑纱）后点击保存，聊天里新发出的卡片就会采用保存后的样式。
- **回到经典界面**：如果主题页面打不开，可以在后台网址末尾加上 `?ui=classic`，或点击页面底部的「打开经典界面」切回默认样式。

## 📜 素材与许可

预览卡片中的视频封面来自《鸣潮》官方 PV，游戏角色与官方图片的权利归原权利人所有。本仓库代码按 [MIT 许可证](LICENSE) 提供。
