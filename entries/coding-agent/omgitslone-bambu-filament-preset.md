---
name: "bambu-filament-preset"
genre: "coding-agent"
url: "https://github.com/OMGitsLone/bambu-filament-preset"
repo: "OMGitsLone/bambu-filament-preset"
license: "MIT"
stars: 38
language: "Python"
created: "2026-12-26"
updated: "2026-12-27"
forks: 4
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 133
archived: false
flags: ["unverified"]
risk_notes: "プリセット値の実機での適合性や印刷結果は独立に確認していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/CY160909/status/2137526507777970338"]
fetched_at: "2026-12-28T22:39:53.350748+00:00"
---

# bambu-filament-preset

## 出来ること

- Bambu Studio用のカスタムフィラメントプリセットを作成し、ユーザープリセットとして導入するAgent SkillとPython CLI。READMEによると、設定済みプリンター・ノズルに合うシステム親プリセットを解決し、ブランド、素材、色のカタログ情報を使ってJSONとクラウド同期用INFOファイルを書き出す。

## 目的・背景

- フィラメントが手元に届く前に、商品ブランド・素材・色に合わせたBambu Studio用プリセットを準備する用途として紹介されている。READMEは、内蔵の親プロファイルとメーカー仕様を基にした16ブランドのカタログ、および120超のカラー値を収録すると説明している。これらの値の実機適合性は未確認。

## 依存関係

- README記載では、CLIヘルパーはPython 3で動作し、追加依存なし。プリンター、ユーザーID、Bambu Studioバージョンの情報をBambuStudio.confから読み取る。

## 実行条件

- README記載の対応OSはmacOS、Windows、Linux。Bambu Studioの設定ディレクトリを自動検出し、必要に応じて--bambu-dirまたはBAMBU_STUDIO_DIRで指定できる。Claude、OpenAI Codex、Gemini / Antigravity向けの導入方法もREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick CLI usageに従い、例として `python3 scripts/add_filament.py --vendor "SUNLU" --material "Silk PLA" --color "Gold" --dry-run` で書き込み前の内容を確認し、必要なら `--dry-run` を外してプリセットを作成する。作成後はBambu Studioを終了して再起動する手順が案内されている。

## 変更履歴

- 2026-12-28: 初回登録
