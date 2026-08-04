# Expo Snack 上传指南

## 📤 步骤

### 1. 访问 Expo Snack
打开 https://snack.expo.dev

### 2. 创建新 Snack
- 点击右上角 "New Snack"
- 选择 "Blank Snack"

### 3. 上传文件
将以下文件拖拽到网页左侧的文件列表中：

```
App.tsx
app.json
package.json
src/
├── components/
│   ├── FilterBar.tsx
│   ├── ImageGrid.tsx
│   ├── ImageViewer.tsx
│   └── MomentCard.tsx
├── screens/
│   ├── HomeScreen.tsx
│   ├── PublishScreen.tsx
│   ├── SettingsScreen.tsx
│   └── AlbumScreen.tsx
├── storage/
│   ├── database.ts
│   ├── MomentRepository.ts
│   └── MediaRepository.ts
├── store/
│   ── momentStore.ts
├── types/
│   └── index.ts
└── utils/
    ├── dateUtils.ts
    ├── imageUtils.ts
    ├── permissionUtils.ts
    └── exportUtils.ts
```

### 4. 修改 package.json 依赖
确保使用 Expo 兼容的依赖：

```json
{
  "dependencies": {
    "expo": "~52.0.0",
    "expo-sqlite": "~15.1.0",
    "expo-image-picker": "~16.0.0",
    "expo-media-library": "~16.0.0",
    "expo-file-system": "~18.0.0",
    "expo-av": "~15.0.0",
    "@react-navigation/native": "^6.0.0",
    "@react-navigation/native-stack": "^6.0.0",
    "react-native-screens": "~4.0.0",
    "react-native-safe-area-context": "~4.12.0",
    "zustand": "^5.0.0",
    "date-fns": "^4.0.0"
  }
}
```

### 5. 运行
- 网页会实时预览
- 点击 "Run on device" 
- 下载 Expo Go App
- 扫码运行

### 6. 构建 APK
使用 EAS Build:
```bash
npm install -g eas-cli
eas login
eas build --platform android --profile preview
```

## 🔗 有用的链接

- Expo Docs: https://docs.expo.dev
- EAS Build: https://docs.expo.dev/build/introduction
