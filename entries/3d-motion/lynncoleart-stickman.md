---
name: "Stick Man"
genre: "3d-motion"
url: "https://github.com/LynnColeArt/stickman"
repo: "LynnColeArt/stickman"
license: "MIT"
stars: 66
language: "Zig"
created: "2026-12-05"
updated: "2026-12-28"
forks: 2
open_issues: 0
commits_30d: 69
commit_cadence: "daily"
commits_90d: 69
size_kb: 3266
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/nagi_aiwatch/status/2130828409903444065"]
fetched_at: "2026-12-28T06:48:43.735633+00:00"
---

# Stick Man

## 出来ること

- 点と枝から3Dモデルを作成し、ポーズやタイムライン上のアニメーションを編集して、アニメーション付きGLBを書き出せる。READMEでは、MCP経由でモデル作成・編集する機能や、B-splineパッチの作成・編集も説明されている。

## 目的・背景

- READMEの説明では、点と枝で人物などの形状を組み立て、編集可能なプロジェクトとして保存し、GLBへ出力するための3Dモデラー兼アニメーションエディター。MCPを通じてエージェントと同じエディター上で編集する方法も記載されている。

## 依存関係

- ソースからビルドする場合はZig 0.16.0、pkg-config、GTK 3およびZstandardの開発用ヘッダーが必要とREADMEに記載。Linuxの実行ファイルはシステムのGTK 3、Cairo、Zstandardライブラリを使用する。macOSのZIP版はHomebrewでgtk+3、librsvg、shared-mime-info、zstdを導入する手順がある。

## 実行条件

- README記載の対象はLinuxとApple silicon搭載Mac。Linuxのバイナリアーカイブ手順はx86-64向けで、Ubuntu 24.04 LTS (amd64) のAPT導入手順も掲載。macOSはmacOS 26 Tahoe以降が必要で、ZIP版アプリは公証なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. アプリを起動し、ビューポートの点から開始する。
2. 「Create isolated point」で点を追加し、Eで枝を伸ばすかBで枝分かれさせる。
3. 関節をドラッグして形を整え、Pointインスペクターで幅・高さ・奥行きを設定する。
4. File → Saveで編集用プロジェクトを保存し、File → Export GLBで頂点カラー付きメッシュを書き出す。

アニメーションは、フレームを移動してポーズを付けるとキーを追加でき、オレンジ色の範囲指定バーでGLB書き出し範囲を選ぶ。

## 変更履歴

- 2026-12-28: 初回登録
