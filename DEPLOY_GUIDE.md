# MomentsApp Expo 部署指南

## 📋 前提条件

- Node.js 18+ 
- GitHub 账号
- Expo 账号（可免费创建）

---

## 🚀 快速部署步骤

### 步骤 1：初始化 Git 仓库

```bash
cd C:\Users\ZJC\Desktop\MomentsApp-Expo
git init
git add .
git commit -m "Initial commit - MomentsApp Expo"
```

### 步骤 2：创建 GitHub 仓库

1. 访问 https://github.com/new
2. 仓库名：`moments-app-expo`（或你喜欢的名字）
3. 设为 **Private** 或 **Public**（推荐 Public 用于学习）
4. 点击 "Create repository"

### 步骤 3：推送代码到 GitHub

```bash
# 替换为你自己的 GitHub 用户名
git remote add origin https://github.com/YOUR_USERNAME/moments-app-expo.git
git branch -M main
git push -u origin main
```

### 步骤 4：配置 EAS Build

1. **安装 EAS CLI**：
```bash
npm install -g eas-cli
```

2. **登录 Expo**：
```bash
eas login
```
如果没有账号，按提示创建（免费）

3. **配置项目**：
```bash
cd C:\Users\ZJC\Desktop\MomentsApp-Expo
eas build:configure
```

### 步骤 5：构建 APK

```bash
# 构建 Android APK（预览版，用于测试）
eas build --platform android --profile preview

# 等待 15-20 分钟，完成后会显示下载链接
```

### 步骤 6：下载 APK

构建完成后：
- EAS 会显示下载链接
- 或访问 https://expo.dev 查看构建历史
- APK 文件有效期 30 天，及时下载

---

## 📱 安装到手机

### 方法 1：直接安装 APK

1. 下载 APK 文件
2. 通过 USB 或 QQ 传输到手机
3. 在手机上点击安装

### 方法 2：使用 Expo Go

1. 在手机应用商店搜索 "Expo Go" 并安装
2. 运行命令获取二维码：
```bash
npx expo start
```
3. 用 Expo Go 扫描二维码

---

## ⚠️ 常见问题

### Q1: 构建失败 - "Build failed"
**解决**: 
- 检查 `eas.json` 配置
- 确保 `app.json` 中的 package 名唯一
- 查看构建日志：`eas build:list`

### Q2: 签名错误
**解决**: 
- EAS 会自动管理签名，无需手动配置
- 如需自定义签名，查看：https://docs.expo.dev/distribution/build-signing/

### Q3: 构建时间太长
**解决**: 
- 首次构建需要 20-30 分钟（下载依赖）
- 后续构建使用缓存，约 10-15 分钟
- Expo 免费用户有构建队列，可能需要等待

### Q4: 构建限制
**Expo 免费计划限制**:
- 每月最多 5 个原生构建
- 无并行构建
- 标准队列优先级

如需更多构建，考虑：
- 等待下个月
- 升级到付费计划
- 使用本地构建（需要 Mac）

---

## 📝 项目文件清单

```
MomentsApp-Expo/
├── App.tsx                 # 主入口文件
├── app.json                # Expo 配置
├── eas.json                # EAS 构建配置
├── package.json            # 依赖配置
├── tsconfig.json           # TypeScript 配置
├── babel.config.js         # Babel 配置
├── .gitignore              # Git 忽略文件
├── assets/                 # 图片资源
│   ├── icon.png           # 应用图标
│   ├── splash.png         # 启动图
│   ├── adaptive-icon.png  # 自适应图标
│   ── favicon.png        # 网页图标
└── src/                    # 源代码（后续添加）
    ├── components/
    ├── screens/
    ├── storage/
    ├── store/
    ├── types/
    └── utils/
```

---

## 🔗 有用链接

- EAS Build 文档：https://docs.expo.dev/build/introduction/
- Expo 构建状态：https://expo.dev/accounts/[your-account]/projects/[your-project]/builds
- EAS CLI 命令：https://docs.expo.dev/more/eas-cli/

---

## ✅ 下一步

1. 替换 `assets/` 目录中的占位图片
2. 复制 `src/` 目录的源代码
3. 按照上述步骤部署

**祝你好运！** 🎉
