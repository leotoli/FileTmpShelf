# Mac App Store 上架操作手册

> 本文档对应工程里的第二个 target `FileTmpShelfAppStore`（沙盒版）。dmg 分发线保持不变。

---

## 1. 两条分发线的差异

| | dmg 版（`FileTmpShelf`） | App Store 版（`FileTmpShelfAppStore`） |
|---|---|---|
| bundle id | `com.filetmpshelf.app` | `com.filetmpshelf.appstore` |
| 沙盒 | 否 | 是（app-sandbox / user-selected.read-write / bookmarks.app-scope） |
| 签名 | Developer ID + 公证 | App Store 分发证书 |
| 应用内更新 | 有（检查 GitHub Releases） | 无（`APPSTORE` 编译条件把整个 UpdateChecker 排除） |
| 数据位置 | `~/Library/Application Support/FileTmpShelf` | `~/Library/Containers/com.filetmpshelf.appstore/…` |
| 产物名 | `FileTmpShelf.app` | `FileTmpShelfAppStore.app`（显示名仍是 FileTmpShelf） |

两套数据互不可见：**老用户从 dmg 版切到商店版等于空货架起步**。

---

## 2. 上架前置

1. Apple Developer Program 账号（已有 Developer ID 证书说明已付费）。
2. App Store Connect 里创建 macOS App：
   - 平台 macOS，bundle id `com.filetmpshelf.appstore`
   - 名称 `FileTmpShelf`（公开商店查询无同名，最终以创建时为准）
   - 定价 ¥1（Tier 1）
3. 证书：`Apple Distribution`（不是 Developer ID）。
4. 准备物料：应用截图（1440×900 / 2560×1600 等）、描述、关键词、隐私政策 URL（App Store 要求，即使不收集数据）。

---

## 3. 构建与导出

```bash
cd FileTmpShelf

# 1) 归档（需在 Xcode 里选好 Apple Distribution 证书与 team）
xcodebuild -project FileTmpShelf.xcodeproj \
  -scheme FileTmpShelfAppStore \
  -configuration Release \
  -archivePath build/FileTmpShelf.xcarchive \
  archive

# 2) 导出（ExportOptions.plist 里 method 用 app-store-connect）
xcodebuild -exportArchive \
  -archivePath build/FileTmpShelf.xcarchive \
  -exportPath build/export \
  -exportOptionsPlist ExportOptions.plist
```

`ExportOptions.plist` 最小内容：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>method</key><string>app-store-connect</string>
  <key>signingStyle</key><string>automatic</string>
  <key>uploadSymbols</key><true/>
</dict>
</plist>
```

## 4. 上传

任选其一：

- **Xcode → Window → Organizer → Distribute App**（最省事，推荐）
- **Transporter.app**（拖入导出的 `.pkg` / `.app`）
- `xcrun altool --upload-app`（老方式，是否仍可用取决于 Xcode 版本，先试 Organizer）

上传后在 App Store Connect 里补齐元数据、选择构建版本、提交审核。

---

## 5. 审核要点（提交前自查）

| 条款 | 本工程状态 |
|---|---|
| 2.4.5(i) 沙盒 | ✅ 已启用，entitlements 见 `FileTmpShelf.sandbox.entitlements` |
| 2.4.5(ii) Xcode 打包、自包含 | ✅ |
| 2.4.5(v) 不请求 root | ✅ |
| 2.4.5(vi) 无 license 屏 | ✅ |
| 2.4.5(vii) 只能经 App Store 更新 | ✅ `APPSTORE` 条件编译已排除全部自更新代码 |
| 2.4.5(viii) 不得使用已废弃技术 | ⚠️ 全局热键用 Carbon `RegisterEventHotKey`。文义有风险，实践中大量上架工具使用。若被拒，改 `MASShortcut`（同为 Carbon 封装，无实质变化）或 `NSEvent` 监听（需辅助功能权限，不建议） |
| 隐私清单 | ✅ `Sources/PrivacyInfo.xcprivacy`，声明 `UserDefaults`（`CA92.1`） |
| 破坏性操作说明 | 建议在描述里明确「拖出 = 移动（源文件不再保留）」，避免审核误判为数据丢失风险 |

---

## 6. 提交前仍需人工验证的项

- [x] **⌘↩ 跳转访达**：已验证可用（真机操作：Finder 跳出并高亮目标文件）。备选修法（父文件夹授权 / 隐藏功能）不再需要
- [ ] **外接盘拔插 / iCloud 占位**：货架条目在拔盘后是否显示「不可达」并在插回后恢复
- [x] ~~旧数据迁移文案~~ —— 已决策：不做。两个版本数据各自独立，商店版空货架起步
- [ ] 首次启动的容器为空，检查默认货架创建是否正常
- [ ] 1 元定价下的收据/退款流程（完全由 Apple 处理）

---

## 7. 已知限制

- 商店版与 dmg 版数据不共享，也不支持同一台机器并存安装（bundle id 不同，其实可并存，但会同时常驻两个菜单栏图标、抢同一个全局热键）。
- 全局热键 ⌥X 同时只能被一个版本注册，后启动的那个会退化。
