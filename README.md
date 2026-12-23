# JMComic3 iOS Web Clip Profile

`.mobileconfig` 描述文件：在 iPhone 桌面添加 **JMComic3** Web Clip 图标（全屏打开 https://jmapp3.cc/）。

## 安装链接（iPhone 用 Safari 打开）

https://raw.githubusercontent.com/ZDJDZDA/jmcomic3-ios-profile/main/JMComic3.mobileconfig

备用：

https://github.com/ZDJDZDA/jmcomic3-ios-profile/raw/main/JMComic3.mobileconfig

## 步骤

1. 在 iPhone 上用 **Safari** 打开上面的 raw 链接（其他浏览器或「文件」App 通常只会下载，不弹安装提示）。
2. 弹出「此网站正尝试下载一个配置描述文件」→ 点「允许」。
3. 打开「设置」→ 顶部「已下载描述文件」→ 点 **JMComic3** → 预览页点「安装」→ 输入锁屏密码 → 再点「安装」。
4. 回到桌面，出现 JMComic3 图标。

## 说明

- 这是 Web Clip 描述文件，不是 IPA，不需要企业证书。
- 图标已重压为 114×114 PNG；Label / URL / FullScreen 与原文件一致。
- 若 raw 链接在 Safari 中只显示 XML 文本或只下载到「文件」，可用 GitHub Pages 的转存工具以 `application/x-apple-aspen-config` MIME 重新吐出该内容，例如 https://akiralereal.github.io/config-installer/ 选择 "Direct URL" 填入上面的 raw 链接。
- 卸载：设置 → 通用 → VPN 与设备管理 → JMComic3 → 移除描述文件。
