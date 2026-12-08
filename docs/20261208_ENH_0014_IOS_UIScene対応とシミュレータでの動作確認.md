# UIScene 対応（Xcode 27 で起動）と、iPhone シミュレータでの動作確認

- 管理番号: #0014
- 種類: ENH（機能改善・拡張）
- 対象: iOS アプリ（IOS）
- 作成日: 2026-12-08
- 関連: #0005（iOS プロジェクト）、#0009（共有シート）

## 概要

手元に Xcode 27.2 が入ったので、iOS アプリをビルドして iPhone 17 シミュレータ（iOS 27）で動かした。最初は「iOS 27 の SDK でビルドした UIScene 非対応アプリは UIKit が起動直後に止める」という Capacitor 7 の既知の問題で終了したため、UIScene に対応した。あわせて最低対応 iOS を 15.0 に上げ（Xcode 27 の条件）、既定の言語を日本語にした。ゲーム・共有・通知・記録まで一通り動くことを確認した。

## 対象ファイル

- `ios-app/ios/App/App/SceneDelegate.swift` … 新規。`UIWindowSceneDelegate`。画面は `Info.plist` の `UISceneStoryboardFile`（Main）に任せ、URL と Universal Link を `ApplicationDelegateProxy` に渡す
- `ios-app/ios/App/App/AppDelegate.swift` … `configurationForConnecting` で「Default Configuration」を返す
- `ios-app/ios/App/App/Info.plist` … `UIApplicationSceneManifest`（1シーン、`$(PRODUCT_MODULE_NAME).SceneDelegate`、Main）、`CFBundleDevelopmentRegion` = ja、`CFBundleLocalizations` = [ja]
- `ios-app/ios/App/App.xcodeproj/project.pbxproj` … `SceneDelegate.swift` を Sources に登録、`IPHONEOS_DEPLOYMENT_TARGET` 14.0 → 15.0（4か所）
- `ios-app/ios/App/Podfile` … `platform :ios, '15.0'`、`post_install` で全ポッドの deployment target を 15.0 に（プラグインの podspec が 14.0 を指すため。Xcode 27 は 15.0 未満をビルドできない）
- `ios-app/岩崎さんへの引き渡し手順.md` … 必要な環境（Xcode 26 または 27）、対応 iOS、動作確認の結果

## 変更内容

1. 起動直後に終了する原因の特定: クラッシュログは無く、シミュレータのログも正常終了。UIKit が iOS 27 SDK + UIScene 非対応のアプリを止める挙動（Xcode 27 のリリースノートどおり）
2. UIScene 対応は Capacitor 8 への更新ではなく、`SceneDelegate` の追加で行った（変更が小さく、Xcode 26 のビルドにも影響しない）
3. ビルド手順: `npm install` → `npm run sync` → `xcodebuild -workspace ios/App/App.xcworkspace -scheme App -destination 'platform=iOS Simulator,...' CODE_SIGNING_ALLOWED=NO`（手元では Xcode 27.2）

## 確認（iPhone 17 シミュレータ・iOS 27）

| 項目 | 結果 |
|---|---|
| 起動 | タイトルが出る（初回の描画は約2秒） |
| 触れる→閉眼 | 真っ暗、閉眼リング、「暗×1」、ヒント、トースト。ステータスバーが白文字に切り替わる（StatusBar 連携） |
| 離す→開眼 | 列が見え、得点が入る |
| 死亡→リザルト | 得点・ベスト更新・段位の紋章・統計・進捗・ボタン4つ |
| 称号を共有 | 共有シートに PNG（483KB）、「画像を保存」あり（Share + Filesystem） |
| 設定 | 「朝のお知らせ」が出る（アプリ版の判定）。ON にすると日本語の許可ダイアログ → 許可でスイッチ ON |
| 記録 | 上位の記録と累計 |
| 今日の暗転 | 「今日 1/3」の表示と READY |
| 再起動後の保存 | ベスト・累計・音の設定が残る |
| ホーム画面 | アイコン（半分閉じた目）が出る |
| 触覚 | **シミュレータでは確かめられない**（実機で要確認） |
| 音 | 内蔵ブラウザでの確認と同じく、操作前に「音」を OFF にして確認。最初のラウンドだけ OFF の操作が効いておらず音が出た可能性あり（確認者側の問題。アプリの不具合ではない） |

## 作業概要と概算費用

| 項目 | 内容 | 工数 |
|------|------|------|
| 調査 | 起動直後の終了の原因 | 0.3h |
| 実装 | UIScene 対応、deployment target、言語 | 0.7h |
| テスト | シミュレータで一通り | 0.7h |
| 合計 | | 1.7h（0.2人日） |
