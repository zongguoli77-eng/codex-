# Codex 认证助手（Codex Auth Helper）

用于解决 Codex CLI 认证问题的 Chrome 扩展：在本地读取已登录 ChatGPT 会话，导出符合 Codex 规范的 `auth.json`。纯本地离线处理，不上传任何数据。

## 目录结构

```text
.
├── README.md                              # 本说明
├── extension/                             # 扩展源码目录（可直接用于 Chrome「加载已解压的扩展程序」）
│   ├── manifest.json                      # Manifest V3 配置
│   ├── background.js                      # Service Worker，获取 chatgpt.com 会话
│   ├── popup/
│   │   ├── popup.html                     # 弹窗页面
│   │   ├── popup.js                       # 转换并导出 auth.json
│   │   └── popup.css                      # 弹窗样式
│   └── icons/
│       ├── icon-16.png
│       ├── icon-48.png
│       └── icon-128.png
└── releases/
    └── codex-auth-helper-v1.0.0.zip       # 干净的分发压缩包（解压后直接是扩展文件，无 macOS 垃圾目录）
```

## 使用方法

1. **获取扩展（二选一）**
   - 直接下载本仓库的 `extension/` 目录；
   - 或下载 `releases/codex-auth-helper-v1.0.0.zip` 并解压到一个文件夹。

2. **载入 Chrome / Edge 扩展**
   - 浏览器地址栏输入 `chrome://extensions/`（Edge 为 `edge://extensions/`）；
   - 打开右上角「开发者模式」；
   - 点击「加载已解压的扩展程序」，选择包含 `manifest.json` 的那个文件夹（即 `extension/` 或压缩包解压后的文件夹）。

3. **导出 auth.json**
   - 打开并登录 https://chatgpt.com/；
   - 点击浏览器地址栏右侧的扩展图标，打开「Codex 认证助手」；
   - 点击导出按钮，浏览器会下载 `auth.json`。

4. **放置到 Codex 配置目录**
   - 将下载的 `auth.json` 放到 Codex 的配置目录，例如 Windows：

     ```text
     C:\Users\Administrator\.codex\auth.json
     ```

   - macOS / Linux 对应为 `~/.codex/auth.json`。若该目录不存在，先创建。

## 安全提示

- `auth.json` 内含 ChatGPT 访问令牌（access token），等同于账号凭证，**切勿分享、上传或提交到任何仓库**；
- 令牌会随登录会话过期，如遇 401/未授权，重新登录 ChatGPT 后再次导出即可；
- 本扩展已声明 `downloads` 权限与 `https://chatgpt.com/` 的 host 权限，仅用于本地读取会话与保存文件。
