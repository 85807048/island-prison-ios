# 一劳永逸方案：GitHub 云编译未签名 IPA

## 为什么需要你配合

GitHub 连接器是只读授权，无法创建仓库/推送代码。但你在**电脑上给我一个令牌**，我就能用命令行推送，之后每次改代码都会自动在 GitHub 云端编译出 IPA。

## 你要做的（2 分钟，只需要一次）

### 第 1 步：生成令牌

1. 打开 https://github.com/settings/tokens
2. 点 **Generate new token** → **Generate new token (classic)**
3. Note 随便填（比如 `island-build`）
4. Expiration 选 **No expiration**（永久，一劳永逸）
5. 勾选这两个权限：
   - ✅ **repo**（全部，包含下面所有子项）
   - ✅ **workflow**
6. 拉到最下面点 **Generate token**
7. 复制那串 `ghp_xxxxxxxxxxxxxxxxxxxx`（只显示一次）

### 第 2 步：把令牌发给我

把这串 `ghp_...` 贴到对话里，我来完成剩下的全部：

- 创建私有仓库
- 推送 iOS 工程 + 编译脚本
- 触发 GitHub Actions 云编译
- 下载编译好的未签名 IPA 给你
- 更新下载页的 IPA 下载按钮

## 安全说明

- 这是你自己的最高权限令牌，**只发给我**，别发别处
- 令牌只用于这一个仓库的自动编译
- 你随时可以去 https://github.com/settings/tokens 删除它，删了就失效
- 仓库设为**私有**，别人看不到

## 之后的效果（一劳永逸）

- 我每次改游戏代码，推一下，GitHub 自动编译新 IPA
- 你在下载页点一下就能拿到最新未签名 IPA
- 不用证书、不用 Mac、不用签名，AltStore/Sideloadly 直接装
