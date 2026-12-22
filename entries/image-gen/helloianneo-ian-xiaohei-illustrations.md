---
name: "Ian Xiaohei Illustrations"
genre: "image-gen"
url: "https://github.com/helloianneo/ian-xiaohei-illustrations"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。READMEではインストール例がリポジトリ全体をコピーしている一方、後段では子ディレクトリのみをインストール対象としている。画像モデルの種類や必要な契約・料金はREADMEに明記されていない。"
repo: "helloianneo/ian-xiaohei-illustrations"
stars: 13611
forks: 1565
open_issues: 21
size_kb: 13200
language: "unknown"
created: "2026-05-27"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ruyi3699/status/2122186398220562734"]
fetched_at: "2026-12-21T13:54:00.697168+00:00"
---

# Ian Xiaohei Illustrations

## 出来ること

- 中国語記事の判断・工程・状態・比喩を抽出し、16:9の手描き風正文插図を設計するCodex Skill。標準では4〜8枚のショットリストとPNGを出力する。白地、黒い線画、少量の赤・橙・青の中国語注記を使い、黒いキャラクター「小黑」が中心動作を担う。画像生成は各画像ごとに実施し、文字の誤りや画風のずれを確認する。編集可能なSVGやPPTXは標準出力に含まれない。

## 目的・背景

- 文章の抽象的な認知要素を一枚につき一つの視覚的な比喩へ変換するためのSkill。既存の作例は画風の校正に使い、構図は文章ごとに再設計する。

## 依存関係

- Codexと画像生成に利用できるモデルが必要とされる。導入例ではGitを使用する。モデル名やバージョン、追加の依存パッケージはREADMEから確認できない。

## 実行条件

- Codexのskillsディレクトリにリポジトリ内のian-xiaohei-illustrations/を配置する。READMEにはBash形式の導入例がある。Windows固有の手順やOS対応範囲は不明。ライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/helloianneo/ian-xiaohei-illustrations.git` で取得する。
2. リポジトリ内の `ian-xiaohei-illustrations/` 子ディレクトリを `${CODEX_HOME:-$HOME/.codex}/skills/` に配置する。README後段の配置対象に従った手順。
3. Codexで `Use $ian-xiaohei-illustrations 先不要生图。请分析下面这篇文章哪里值得配图，输出 5 张左右的 shot list。` と指示し、記事を貼る。
4. 計画を確認後、画像生成を指示する。READMEの保存先は `assets/<article-slug>-illustrations/`。文字や構図を確認し、誤字が多ければ注記を減らして再生成する。

## 変更履歴

- 2026-12-22: 初回登録
