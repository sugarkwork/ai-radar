---
name: "OxyBrush"
genre: "3d-motion"
url: "https://github.com/crisprintsstuff/OxyBrush"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿のブラシ16種類に対しREADMEは21種類と記載。 元投稿はブラシ16種類とするが、READMEは21種類と記載。実機での動作・再現性は未確認。"
repo: "crisprintsstuff/OxyBrush"
stars: 62
forks: 6
open_issues: 4
size_kb: 196785
language: "Rust"
created: "2026-10-31"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134785923669807530"]
fetched_at: "2026-12-21T08:29:19.177820+00:00"
---

# OxyBrush

## 出来ること

- ブラシによる造形、ストロークの安定化、マスク、頂点ペイント、対称操作、細分化、ボクセル再メッシュ、リトポロジーを提供するとREADMEに記載。

## 目的・背景

- 3Dモデルを粘土のように造形するオープンソースアプリ。コンセプトアート、キャラクター、ミニチュア、3Dプリント向けの制作を想定。

## 依存関係

- Linuxポータブル版はVulkanまたはOpenGLドライバーとglibc 2.35以上が必要。Flatpak版はランタイム用のFlathubリモートが必要。

## 実行条件

- macOS 11以上（Apple Silicon・Intel）、Windows 10/11 64ビット、Linux x86_64向け配布物を案内。READMEはmacOS版の未公証、Windows版のコード署名未実施を明記。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Releasesから対象OSの配布物を取得し、READMEの手順で導入する。起動時に球を選び、モデル上でドラッグして造形する。Shiftで平滑化、Ctrlでマスク、Altで反転。Ctrl+Sで保存、Ctrl+Eで書き出す。

## 変更履歴

- 2026-12-22: 初回登録
