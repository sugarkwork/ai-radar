---
name: "StrokeMouse"
genre: "other"
url: "https://github.com/Licoy/StrokeMouse"
repo: "Licoy/StrokeMouse"
license: "AGPL-3.0"
stars: 266
language: "Swift"
created: "2026-07-16"
updated: "2026-12-26"
forks: 20
open_issues: 2
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 83
size_kb: 25899
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2131375963326026175"]
fetched_at: "2026-12-27T16:53:27.928248+00:00"
---

# StrokeMouse

## 出来ること

- マウスボタンを押しながら描くジェスチャー、修飾キーを1つ押して描くトラックパッド操作、実験的なマルチフィンガー操作を設定し、ショートカット、アプリ起動、ウィンドウ操作、メディアキー、Shell、AppleScriptなどを割り当てられる。ジェスチャーは全体またはアプリ別に設定可能。サイドボタン割り当て、スクロール調整、設定のJSONインポート・エクスポートにも対応する。

## 目的・背景

- macOSでマウスとトラックパッドのジェスチャーをカスタマイズするメニューバーアプリ。設定と処理はローカルで行うとREADMEに記載されている。

## 依存関係

- 開発ビルドにはXcode 16以降が必要。AppleScriptで他のアプリを操作する場合はAutomation権限が必要。

## 実行条件

- macOS 14 Sonoma以降。描画ジェスチャーにはマウスまたはトラックパッドを利用できる。マルチタッチ操作にはMac内蔵トラックパッドまたはMagic Mouseが必要。外付けMagic Trackpadはベストエフォート対応で、機種やmacOSリリースにより異なる。グローバルな入力監視、ショートカット注入、ウィンドウ操作にはAccessibility権限が必要。Touch GesturesはAppleの非公開MultitouchSupportを実行時に利用する実験的機能で、macOS更新後に動作しなくなる可能性がある。

対応言語: README記載のUI言語: 英語、簡体字中国語、繁体字中国語、韓国語、日本語、ロシア語、フランス語、ウクライナ語。ジェスチャー機能に自然言語入力・出力は記載されていない。（出典: https://github.com/Licoy/StrokeMouse）
日本語対応: UIは日本語対応。自然言語処理機能の日本語対応を示す記載はない。（出典: https://github.com/Licoy/StrokeMouse）

## 最短手順

- README記載のHomebrew手順: `brew install --cask licoy/tap/strokemouse`。初回起動後、またはSettings → PermissionsからGuide Meを使い、System SettingsでStrokeMouseをAccessibilityの許可リストに追加する。

## 変更履歴

- 2026-12-27: 初回登録
