---
name: "GC Minimal Zine Poster"
genre: "prompt-design"
url: "https://github.com/LiamGvchi/gc-minimal-zine-poster"
repo: "LiamGvchi/gc-minimal-zine-poster"
license: "MIT"
stars: 7628
language: "unknown"
created: "2026-07-12"
updated: "2026-08-13"
forks: 339
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1173
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順・生成品質・写真の保持結果は独立に検証していないため、実用性と再現性は未確認。生成品質や写真保持はホスト環境で利用できるモデルに依存するとREADMEに記載。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/bkdgiffug/status/2122292597758562671"]
fetched_at: "2026-12-21T21:48:09.033026+00:00"
---

# GC Minimal Zine Poster

## 出来ること

- 公式READMEによると、テーマ、短文、記事案、物、雰囲気、写真、参考資料から、紙の質感を使ったミニマルな縦型ポスター、画像生成用プロンプト、または再利用可能なビジュアルシステムを作るCodex Skill。Generate、Photo Input、Reference Analysis、Prompt-only、Analyze + Generateの各モードが記載されている。既定の画面比率は3:5で、余白、セリフ体やタイプライター体、印刷・スキャン由来の質感などを使う。これらは作者が説明する機能と表現方針であり、生成結果の独立評価ではない。

## 目的・背景

- READMEは、曖昧な構図表現を具体化し、意図しない海洋モチーフや一般的なピクトグラムを避ける品質チェックと回帰評価をv0.3.1で追加したと説明している。写真入力では人物の同一性や服装の保持を指定できるが、保持結果はホスト環境のモデルに依存するとREADMEに記載されている。

## 依存関係

- README記載の要件はCodexまたは互換性のあるSkill実行環境。参考画像分析と品質確認には画像の検査機能、GenerateおよびAnalyze + Generateには組み込み画像生成機能が必要。パッケージにはスクリプト、外部フォント、APIキー、ダウンロード済み実行時素材は含まれないとREADMEに記載。

## 実行条件

- Skill名は`gc-minimal-zine-poster-v0-3`。READMEの導入例はリポジトリを`~/.codex/skills/gc-minimal-zine-poster-v0-3`へcloneする方法。Skillがすぐ表示されない場合はCodexを再起動する。生成品質と写真保持はホスト環境で利用可能なモデルに依存するとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/LiamGvchi/gc-minimal-zine-poster.git ~/.codex/skills/gc-minimal-zine-poster-v0-3`で導入し、Codexで「Use $gc-minimal-zine-poster-v0-3 to make a poster about a rainy secondhand bookstore.」のように依頼する。写真から作る場合は写真を入力し、人物の同一性と服装を保ちレイアウトと紙の質感のみ変更するよう指定する。

## 変更履歴

- 2026-12-22: 初回登録
