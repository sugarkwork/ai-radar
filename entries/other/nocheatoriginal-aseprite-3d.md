---
name: "Poly 3D for Aseprite"
genre: "other"
url: "https://github.com/nocheatoriginal/aseprite-3d"
repo: "nocheatoriginal/aseprite-3d"
license: "unknown"
stars: 3
language: "Lua"
created: "2026-12-08"
updated: "2026-12-21"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 2350
archived: false
flags: ["unverified"]
risk_notes: "READMEではリポジトリのライセンスが確認できません。利用・再配布条件は不明です。機能説明はREADMEの記載に基づき、独立した動作確認はしていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136476811467084075"]
fetched_at: "2026-12-26T04:24:45.529531+00:00"
---

# Poly 3D for Aseprite

## 出来ること

- READMEによると、Aseprite上でローポリ3Dモデルを作成し、Asepriteのツールでモデルに直接ペイントできます。メッシュはスプライト内に保存され、UVは自動生成されるとの説明です。単一画像、ターンテーブル、タグ付き4方向・8方向スプライトシートへのレンダリングに対応し、OBJ/MTL/PNGまたはGLBへ出力できます。

## 目的・背景

- 通常のAsepriteキャンバスでピクセルアート向けの3Dモデルを作り、ペイントやレンダリング、他ツール向けの書き出しを行うための拡張機能としてREADMEで紹介されています。

## 依存関係

- README記載の基本利用要件はAseprite 1.3以降です。MCPサーバー利用ではNode.js 18以降と、リポジトリ内での初回 npm install が必要とされています。

## 実行条件

- READMEの導入手順は、dist/poly3d.aseprite-extensionをダウンロードしてダブルクリックするか、Asepriteの Edit → Preferences → Extensions → Add Extension から追加する方法です。初回書き出し時はファイル書き込み許可を求められると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- File → New → New 3D Model… でモデルを作成し、Asepriteのペイントツールで直接描画して Cmd/Ctrl+S で保存します。Sprite → Poly 3D → Render Model to Sprite… または Export Model… からレンダリング・書き出しを行います。

## 変更履歴

- 2026-12-26: 初回登録
