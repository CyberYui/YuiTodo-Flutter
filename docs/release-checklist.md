# YuiTodo 发布清单（Release Checklist）

> 每次发版按顺序执行；本文件随仓库跟踪（`docs/` 下其余草稿仍仅本地保留）。

## 0. 前置条件

- [ ] 所有待发布改动已在 `main`，`git status` 干净（`build/` 等已清理）。
- [ ] **DSH 审计已通过**（DSH 只在每次 release 时做只读审计）。
- [ ] `flutter --version` 与本机对齐（当前 CI 钉死 **Flutter 3.47.2**）。
- [ ] 本次改动已在真机或模拟器做过关键流程回归。

## 1. 版本号双写

- [ ] `pubspec.yaml`：`version: X.Y.Z+N`（`N` 为递增的 versionCode）。
- [ ] `android/app/build.gradle.kts`：`versionName = "X.Y.Z"`（`versionCode` 自动取 `flutter.versionCode`）。
- [ ] 两处必须一致；不一致时以 `aapt2 dump badging` 的结果为准复查。
- [ ] 确认 `android/local.properties` 里的 `flutter.versionName` / `flutter.versionCode` 已刷新为新值（`flutter build` / `flutter pub get` 会自动更新；若直接跑 `./gradlew` 则不会，需手动核对）。

## 2. README 同步

- [ ] 顶部 Version 徽章 `Version-X.Y.Z`。
- [ ] 「版本变化」只保留当前版本 `<details>`（历史版本去 Releases 看）。
- [ ] 下载说明中的 `YuiTodo-vX.Y.Z.apk`、字体说明中的当前版本、分支表的版本号。
- [ ] 不要恢复静态的 `Build-Passing` 徽章（已换成 GitHub Actions 真实状态徽章）。

## 3. 质量门禁

```bash
flutter analyze
flutter test
dart format --output=none --set-exit-if-changed lib test
```

- [ ] `flutter analyze`：`No issues found!`
- [ ] `flutter test`：全部通过（当前 69 项）。
- [ ] 格式检查退出码 0（CI 已改为真闸门，不再 `continue-on-error`）。

## 4. 构建与签名（自签名，不上架）

签名材料**不在仓库里**：`android/key.properties`（已 gitignore）指向仓库外 keystore；
CI 通过 Actions secrets `ANDROID_KEYSTORE_BASE64` / `ANDROID_KEYSTORE_PASSWORD` /
`ANDROID_KEY_ALIAS` / `ANDROID_KEY_PASSWORD` 还原。

- [ ] 确认本机 `android/key.properties` 存在且指向仓库外 keystore。
- [ ] 构建：`flutter build apk --release`
- [ ] 验证签名（应为 `CN=YuiTodo`，不是 `Android Debug`）：

```bash
~/Library/Android/sdk/build-tools/36.0.0/apksigner \
  verify --print-certs build/app/outputs/flutter-apk/app-release.apk
```

- [ ] 校验版本：`aapt2 dump badging build/app/outputs/flutter-apk/app-release.apk | grep ^package`
- [ ] 记录 APK 的 SHA-256：

```bash
shasum -a 256 build/app/outputs/flutter-apk/app-release.apk
```

说明：
- release 已开启 R8（`isMinifyEnabled`）与 `isShrinkResources`。
- release 仅打包 `arm64-v8a` + `armeabi-v7a`（x86_64 仅模拟器，debug 仍包含）。
- **换签名提示**：v4.9.4 及之前是 debug 签名；换成正式签名后，已安装旧版无法覆盖升级，
  需先备份数据并卸载重装（是否这样做由项目维护者确认）。

## 5. 提交、PR 合并、标签与推送

> `main` 已启用分支保护：不能直接推送，必须走 PR，且 `test` + `build` 全绿、分支更新到 `main` 最新后才能合并（普通 merge commit）。

- [ ] 从最新 `main` 新建分支，提交版本号与 README 改动并推送分支：

```bash
git fetch origin && git switch -c release/vX.Y.Z origin/main
# 本地校验通过后
git push -u origin release/vX.Y.Z
```

- [ ] 开 PR（base `main`）：

```bash
gh pr create --base main --head release/vX.Y.Z --title "..." --body "..."
```

- [ ] 等 PR 的 CI `test` + `build` 全部通过；确认分支已更新到 `main` 最新（strict）；然后合并（普通 merge commit，不要 squash）：

```bash
gh pr merge <编号> --merge
```

- [ ] 回到 `main` 并同步：`git switch main && git pull --ff-only origin main`
- [ ] 在合并后的 `main` 提交上打 tag 并推送：

```bash
git tag -a vX.Y.Z -m "YuiTodo vX.Y.Z"
git push origin vX.Y.Z
```

- [ ] 确认 `git rev-parse 'vX.Y.Z^{}'` 等于 `main` 的提交。

## 6. CI 与 GitHub Release

- [ ] PR 的 **CI `test` + `build` 全部变绿**（分支保护已强制）；合并后 `main` 的 CI 也应全绿。
- [ ] 下载 CI 的 `app-release` artifact 或使用本机构建产物，核对其 SHA-256 与签名。
- [ ] 记录发布来源：CI run 链接 / run id、artifact 名称与 SHA-256（与 GitHub 资产 digest 及本地复算一致）。CI artifact 保留 **30 天**，长期追溯以 Release 资产 digest 与本地归档哈希为准。
- [ ] 创建 Release（Latest），上传 `YuiTodo-vX.Y.Z.apk`（优先使用已核验的 CI artifact）。
- [ ] 写发布说明（`docs/release-notes-vX.Y.Z.md`，仅本地）。

## 7. 归档与清理

- [ ] 复制最新 APK 到 `~/Downloads/YuiTodo-APKs/YuiTodo-vX.Y.Z.apk`，删除旧版本 APK。
- [ ] 删除 `build/` 构建产物。
- [ ] 确认 `android/key.properties`、`*.jks`、`*.keystore` 未被 `git status` 跟踪。

## 8. 发布后

- [ ] 把结果交给 DSH 做发布审计（commit hash、CI run 链接、APK 哈希、签名指纹）。
- [ ] 真机安装验证（注意签名变更影响）。
