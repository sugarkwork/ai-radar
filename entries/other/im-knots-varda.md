---
name: "Varda VJ"
genre: "other"
url: "https://github.com/im-knots/varda"
repo: "im-knots/varda"
license: "MIT"
stars: 66
language: "Rust"
created: "2026-05-01"
updated: "2026-12-07"
forks: 7
open_issues: 3
commits_30d: 20
commit_cadence: "daily"
commits_90d: 100
size_kb: 89308
archived: false
flags: []
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
risk_notes: ""
sources: ["https://x.com/dextune/status/2120932135225672018"]
fetched_at: "2026-12-08T03:44:53.536229+00:00"
---

# Varda VJ

## 出来ること

- READMEでは、映像・カメラ・シェーダー・ストリーム・画像などのソースをデッキ、チャンネル、サーフェス経由で出力へルーティングできると説明されています。Performance modeではライブミキサー操作、Arrangement modeでは同じシーンのタイムライン編集に対応するとしています。投影マッピング用のステージエディター、サーフェスのワープとエッジブレンディング、シーン・会場・MIDI状態の保存と復元も記載されています。

## 目的・背景

- READMEは、放送映像のワークフローをライブビジュアルに適用するツールと説明しています。ライブ操作と、ショーのタイムラインに沿った再生の両方で同じシーンを扱う設計です。

## 依存関係

- ソースからのビルドには安定版Rustが必要です。READMEはGPU要件として、macOSではMetal、LinuxではVulkanを挙げています。OSごとの追加パッケージはREADMEのビルド手順を参照してください。

## 実行条件

- READMEはLinux、Intel・Appleチップ搭載macOS、Windowsに対応すると記載しています。リリース版はLinuxのFlatpakまたはAppImage、macOSのUniversal DMG、WindowsのPortable ZIPから導入できます。macOS版は初回起動前に隔離属性を解除する手順があり、Apple Developer証明書で署名されていないためGatekeeperがブロックするとREADMEに記載されています。Windows版はコード署名されておらず、Visual C++ Redistributableが必要な場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のリリース導入方法：LinuxではReleasesページからFlatpakまたはAppImageを取得し、Flatpakは `flatpak install --user Varda-<version>-x86_64.flatpak` の後に `flatpak run io.github.im_knots.varda` を実行します。AppImageは `chmod +x Varda-<version>-x86_64.AppImage` を実行してから `./Varda-<version>-x86_64.AppImage` で起動します。macOSではUniversal DMG内のVarda.appをApplicationsへ移し、README記載の初回起動手順を実施します。WindowsではZIPを展開して `varda.exe` を起動します。

## 変更履歴

- 2026-12-08: 初回登録
