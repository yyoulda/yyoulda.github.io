# youlda.github.io

**youlda 的个人主页**

简单、自包含的单页静态个人主页（`index.html`），用于展示个人介绍、研究方向、荣誉成果与技术栈。无需任何构建依赖，可直接通过 GitHub Pages 托管。

## 页面内容

- 关于我：安全方向研究者/工程师，密码学与 CTF 方向
- 研究方向：现代密码学、Web 安全、安全工具工程、竞赛攻防
- 荣誉成果：2026“天网杯”网络安全大赛 二等奖（CTF · Crypto）
- 技术栈：RSA/ECC/AES、Python/Go、BurpSuite/GDB 等
- 示例代码段与联系方式

> 说明：本主页公开后不含任何真实姓名、联系方式等个人身份信息，对外自称呼为 **youlda**。

## 部署

1. 推送本仓库到 GitHub（仓库名须为 `youlda.github.io`）。
2. 在仓库 Settings → Pages 中，Source 选择 **GitHub Actions**（Jekyll 工作流）或 **Deploy from a branch → master / root**。
3. 访问 `https://youlda.github.io/` 即可。

## 目录说明

- `index.html` — 主页入口（唯一的面向用户页面）
- `_config.yml` 等 — 由 Academic Pages 模板初始化的 Jekyll 配置，可在后续按需扩展博客 / 项目等模块