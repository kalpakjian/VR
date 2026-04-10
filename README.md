# VR 演示項目

## 項目概述

這是一個基於 Unity 引擎的 PC VR 演示項目，專為 ERB VR 2025 課程設計。項目包含多個 VR 場景和互動演示，適用於體驗虛擬現實技術。

## 項目結構

```
Assets/
├── VR/                          # VR 相關資源
├── XR/                          # XR 輸入和互動
├── Oculus/                      # Oculus 插件和集成
├── Plugins/                     # 第三方插件
├── Resources/                   # 運行時資源
├── Settings/                    # 項目設置
├── Blink/                       # 眨眼功能相關
└── StreamingAssets/             # 流媒體資源

Scenes:
├── VR.unity                     # 主 VR 場景
├── VersionOne.unity             # 版本一場景
└── rigthtplace.unity            # 位置演示場景
```

## 系統要求

- **Unity 版本**: 請參考 `ProjectSettings/ProjectVersion.txt`
- **支持平台**: PC 端 VR（Oculus、SteamVR 等）
- **渲染管線**: Universal Render Pipeline (URP)
- **硬體需求**:
  - VR 頭顯設備（Oculus Rift 或相容設備）
  - 支持 OpenXR 的 PC

## 快速開始

1. **打開項目**
   ```
   使用 Unity Hub 打開此項目資料夾
   ```

2. **加載場景**
   - 打開 `Assets/VR.unity` 作為主場景
   - 或選擇其他可用場景進行測試

3. **運行項目**
   - 連接 VR 設備
   - 在 Unity Editor 中點擊 Play 按鈕運行

## 主要功能

- ✅ VR 互動系統
- ✅ Oculus 集成支持
- ✅ 眨眼識別功能
- ✅ 多場景演示
- ✅ 觸發事件系統

## 配置

### Audio Manager
項目配置了音訊管理系統，位於 `ProjectSettings/AudioManager.asset`

### Physics Settings
物理設置可在 `ProjectSettings/DynamicsManager.asset` 中調整

### 渲染設置
通用渲染管線配置：`ProjectSettings/URPProjectSettings.asset`

## 常見問題

### Q: 如何切換場景？
A: 使用 File → Open Scene 菜單打開 `Assets/` 下的其他 `.unity` 檔案

### Q: VR 輸入無回應？
A: 檢查 XR 插件在 `Assets/XR/` 中是否正確配置，並確認 VR 設備已連接

### Q: 如何添加新功能？
A: 在對應的功能資料夾中建立新指令碼，並將其關聯到場景物件

## 許可證

此項目為教學用途，僅供 ERB VR 2025 課程使用。

## 聯絡方式

如有問題或建議，請聯絡課程講師。

---

**最後更新**: 2026 年 4 月
