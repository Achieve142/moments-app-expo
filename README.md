# MomentsApp - Expo 版本

##  在线构建

### 方法 1：Expo Snack（推荐）

1. 访问 https://snack.expo.dev
2. 创建新 Snack
3. 上传项目文件
4. 扫码在手机上运行

### 方法 2：EAS Build

1. 安装 EAS CLI: `npm install -g eas-cli`
2. 登录 Expo: `eas login`
3. 配置 EAS: `eas build:configure`
4. 构建 APK: `eas build --platform android --profile preview`

## 📦 依赖安装

```bash
npm install
```

## ️ 构建 APK

```bash
# 开发版本
npm run android

# 生产版本
eas build --platform android --profile production
```

## 📱 在手机上运行

1. 安装 Expo Go (App Store / 应用宝)
2. 运行 `npm run start`
3. 扫码运行

## ️ 注意事项

- 需要使用 Node.js 18+
- 首次构建需要 10-20 分钟
- APK 输出在 builds/ 目录
