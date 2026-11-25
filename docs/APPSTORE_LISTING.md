# App Store 上架物料

> 提交时把本文件内容粘贴到 App Store Connect 对应字段。中文为主，英文为可选补充。

---

## 1. 应用名称（30 字符内）

```
FileTmpShelf
```

## 2. 副标题（30 字符内）

```
拖文件到手边，拖出去就是移动
```

## 3. 描述（4000 字符内）

```
FileTmpShelf 是一个常驻菜单栏的「临时文件货架」。

按 ⌥X 唤出浮动面板，把任意位置的文件或文件夹拖进来——只记录路径，不复制文件本体。20GB 的视频也是秒级挂上，不占额外磁盘空间。

要用了？直接从面板拖到桌面、Finder 或任何支持拖放的应用里，文件会被真实移动到目标位置，货架条目自动消失。

■ 和别人不一样的地方

大多数同类工具是「复制型」：拖出去只是复制一份，源文件还留着，你还得自己回头删。

FileTmpShelf 是「移动型」：拖出即为移动，源位置不再保留。对「搬运素材」「整理下载目录」这类场景，省掉了一次复制、一次等待、一次清理。

■ 核心功能

· ⌥X 全局唤出，面板出现在鼠标所在的屏幕
· 拖入即挂载，零拷贝，只存路径引用
· 拖出即移动，跨磁盘时自动「复制 → 校验完整性 → 删除源文件」，失败绝不丢源文件
· 多货架：按项目分组，条目互相隔离
· 支持 ⌘ 多选、⇧ 区间选择，批量拖出
· 失效条目自动标记，一键清理
· 面板透明度、快捷键、开机启动均可自定义

■ 隐私

不联网、不收集任何数据、不上传统计。你的文件路径只保存在本机。

■ 系统要求

macOS 13 或更高，Apple 芯片（M 系列）。
```

## 4. 关键词（100 字符内，逗号分隔）

```
文件管理,拖放,暂存,中转,货架,文件移动,效率,菜单栏,Finder,素材整理
```

## 5. 分类

- 主分类：效率（Productivity）
- 次分类：工具

## 6. 版权

```
© 2026 leotoli
```

## 7. 定价

- 中国区：¥1（Tier 1）
- 其他区：对应 $0.99 档

## 8. 隐私声明

App Store Connect 的「App 隐私」部分按以下填：

- 是否收集数据：**否**
- 追踪：**否**

隐私政策 URL（需自行托管，例如 GitHub Pages / 仓库 raw 链接）内容见下节。

---

## 9. 隐私政策正文（可直接作为页面内容）

```
FileTmpShelf 隐私政策

最后更新：2026-11-25

一、我们不收集任何数据

FileTmpShelf 不收集、不存储、不传输任何个人信息或使用数据。应用内没有分析 SDK、没有广告、没有第三方服务。

二、本地存储的内容

应用仅在本机的应用容器内保存以下内容，用于恢复你的货架：
- 你拖入货架的文件路径
- 用于跨重启访问这些文件的系统书签（security-scoped bookmark）
- 你的偏好设置（快捷键、面板透明度、开机启动等）

这些数据不会离开你的设备，卸载应用即随之删除。

三、文件访问

应用只访问你亲手拖入货架的文件。拖出到其他位置时，文件会被真实移动到目标位置（这是应用的核心功能）。

四、网络

应用不发起任何网络请求。

五、联系方式

如有疑问，请通过 GitHub 仓库提交 Issue：https://github.com/leotoli/FileTmpShelf
```

---

## 10. 审核备注（App Review Information → Notes）

提交时填这段，减少被误判为「破坏性操作」的概率：

```
FileTmpShelf is a drag-and-drop shelf for macOS.

Test steps:
1. Launch the app. A tray icon appears in the menu bar. Press ⌥X to show the shelf panel.
2. Drag any file from Finder into the panel. The file is added as a path reference (no copy is made).
3. Drag the item out of the panel to any folder in Finder. The file is moved to that location and the item is removed from the shelf.

Important design note: dragging out performs a real move, not a copy. This is the app's core feature and is stated in the app description and in the UI. When moving across volumes, the app copies first, verifies the copy, and only then deletes the source — on any failure the source file is preserved.

The app does not collect data, does not make network requests, and stores only file paths plus security-scoped bookmarks inside its sandbox container.

Sandbox entitlements used: app-sandbox, files.user-selected.read-write, files.bookmarks.app-scope.
```

---

## 11. 截图建议（3–5 张，2880×1800 或 1440×900）

| # | 画面 | 说明 |
|---|---|---|
| 1 | 面板装满 4–5 个文件 | 主视觉，展示货架形态 |
| 2 | 从面板拖出的瞬间 | 体现「拖出即移动」 |
| 3 | 多选状态（2–3 个条目高亮） | 展示批量操作 |
| 4 | 设置页 | 展示可配置项 |
| 5 | 菜单栏 + 面板同框 | 展示常驻形态 |

截图需真机截取（无法脚本生成），建议在干净桌面背景下拍。
