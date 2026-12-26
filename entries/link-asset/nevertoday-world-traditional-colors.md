---
name: "中国伝統色ワークスペース"
genre: "link-asset"
url: "https://github.com/nevertoday/world-traditional-colors"
repo: "nevertoday/world-traditional-colors"
license: "GPL-3.0"
stars: 1268
language: "HTML"
created: "2026-06-03"
updated: "2026-12-05"
forks: 127
open_issues: 17
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 1078684
archived: false
flags: ["unverified"]
risk_notes: "画像カードや配色データ自体のライセンス、商用利用、帰属表記の条件は添付READMEで確認できない。リポジトリのGPL-3.0表記を素材自体の利用条件とみなさないこと。印刷用途では媒体ごとの色確認が必要とREADMEに記載。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xclayo/status/2132607885041426920"]
fetched_at: "2026-12-26T17:58:01.472893+00:00"
---

# 中国伝統色ワークスペース

## 出来ること

- READMEによると、中国伝統色742色のカード、8,904件の配色セット、色名やHEXなどでの検索、5色パレット生成、実場面プレビュー、2色のコントラスト確認、shadcn向けテーマとターミナル配色の作成機能を備える。高解像度カードはPNGと説明されている。これらはREADMEの説明に基づく機能情報で、独立した動作確認はしていない。

## 目的・背景

- 色の値を一覧するだけでなく、背景・見出し・ボタンなどの用途や組み合わせを検討し、実際のレイアウトで確認してテーマにまとめるためのワークスペースとして説明されている。READMEは、色の値が資料・画面・印刷工程・インク・素材によって変わるため、本番印刷前に実媒体で確認するよう案内している。

## 依存関係

- READMEに記載されたローカル起動手順は `npm run manifest`、`npm run readme`、`npm run start`。必要なNode.js版や追加依存関係は添付READMEから確認できない。

## 実行条件

- 静的サイトとして説明されている。READMEの手順ではリポジトリ内でnpmスクリプトを実行し、ブラウザーで開く。実行環境のバージョン条件は記載を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 対象はGitHubリポジトリ内のコード。README本文はMIT Licenseと記載する一方、GitHubのリポジトリ欄はGPL-3.0 licenseと表示し、LICENSEファイルは674行の複数ライセンス資料です。適用範囲とライセンスの食い違いを公開ページの表示だけでは確定できないため、コードの許諾条件は要確認。quote: “Released under the MIT License.” / リポジトリ表示: “GPL-3.0 license”（出典: https://github.com/nevertoday/world-traditional-colors）
商用利用: 不明（確認資料に明記なし）。
クレジット表記: 不明（確認資料に明記なし）。
対応ファイル形式: リポジトリで配布・記載されるコードは静的サイト一式。色カード画像はPNG、調和データはMarkdownとCSVとREADMEに記載。CONTRIBUTINGには追加カード画像の推奨形式としてPNG/JPG/JPEG/WEBPが記載されています。コード自体のファイル形式一式・対応版についての明記は確認できません。quote: “742 high-resolution PNG cards”; “available as both Markdown and CSV”; “images ... PNG, JPG, JPEG 或 WEBP”（出典: https://github.com/nevertoday/world-traditional-colors）

## 最短手順

- README記載のClaude Code向け手順は、リポジトリをcloneし、`skills/xxd-palette-builder`を`~/.claude/skills/`へコピーする方法。サイトをローカルでプレビューする場合は `npm run manifest`、`npm run readme`、`npm run start` の順に実行する。

## 変更履歴

- 2026-12-26: 初回登録
