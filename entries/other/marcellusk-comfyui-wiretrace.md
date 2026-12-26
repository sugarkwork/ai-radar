---
name: "ComfyUI Wire Trace"
genre: "other"
url: "https://github.com/marcellusk/ComfyUI-WireTrace"
repo: "marcellusk/ComfyUI-WireTrace"
license: "MIT"
stars: 0
language: "JavaScript"
created: "2026-12-24"
updated: "2026-12-24"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 179
archived: false
flags: ["unverified"]
risk_notes: "元投稿抜粋はComfyUI v0.50.0の画像拡大機能を紹介しているが、添付READMEの対象はWire Trace拡張で、Kandinsky ImageSR 2.0との関係は確認できない。README記載の動作・対応環境は作者の説明であり、独立した実機検証ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/twryunosuke/status/2136299081752629491"]
fetched_at: "2026-12-26T22:39:03.792367+00:00"
---

# ComfyUI Wire Trace

## 出来ること

- ComfyUIのワイヤーをクリックすると、接続元から接続先までの経路を強調表示する。ワイヤーが近接している箇所では同じ位置を再クリックして選択を切り替えられ、Rerouteをクリックして経路をたどれる。設定ではトレースの有効・無効、動く破線、背景の暗さを変更できる。READMEではワークフロー自体を変更しない表示用拡張と説明されている。

## 目的・背景

- ノード間の接続経路を見分けやすくするためのComfyUI拡張。

## 依存関係

- READMEによると、モデルや追加ダウンロードは不要。

## 実行条件

- READMEではComfyUI 0.33.0（interface version 1.49.6）のclassic viewおよびNodes 2.0でテストしたと説明。より古いバージョンでは動作しない場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手動導入: 配布zipを展開し、中のComfyUI-WireTraceフォルダーをComfyUIのcustom_nodesにコピーしてComfyUIを再起動する。使用時はワイヤーをクリックして経路を表示し、Escキーまたは空白部分のクリックで解除する。

## 変更履歴

- 2026-12-26: 初回登録
