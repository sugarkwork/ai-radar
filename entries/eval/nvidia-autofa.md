---
name: "NVIDIA AutoFA"
genre: "eval"
url: "https://github.com/NVIDIA/AutoFA"
flags: ["unverified"]
risk_notes: "投稿の「失敗理由を正確に特定」は精度保証として確認できない。READMEは検出器のカバレッジと証拠の提示を説明している。GitHub APIのライセンス判定はunknownだが、READMEはApache-2.0とCC-BY-4.0を表示している。適用範囲は添付資料では不明。 GitHub APIでライセンスを確認できていません。"
repo: "NVIDIA/AutoFA"
stars: 1022
forks: 101
open_issues: 32
size_kb: 109237
language: "Python"
created: "2026-11-17"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RoundtableSpace/status/2133498687863111832"]
fetched_at: "2026-12-25T05:34:26.870378+00:00"
---

# NVIDIA AutoFA

## 出来ること

- NeMo Gym・Harborのローカル評価ログやリモートのEvalRDL実行結果を分析する。繰り返す失敗パターンからPython検出器を作成し、カバレッジと根拠を示す。既定の分類体系による失敗分類、評価不正の事前チェック、トークン数やツール利用などの比較、ローカル画面での証拠閲覧にも対応するとREADMEは説明している。

## 目的・背景

- 評価スコアだけでは失敗の原因を説明できないため、ログからのボトムアップなパターン発見と、既知の分類体系によるトップダウンな分類を組み合わせる。

## 依存関係

- READMEではuvと、ログイン済みのClaude CodeまたはCodex CLIを要求する。LLM判定器・検出器には設定可能なOpenAI互換エンドポイントを使用し、必要な場合はLLM_API_KEYを.envに設定する。

## 実行条件

- READMEの手動セットアップ例はPython 3.12を指定する。評価ログがなくても同梱のLiveCodeBench実行例を利用できる。対応OSの明記は添付範囲では確認できない。結果は~/.autofa/に保存されると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- git clone https://github.com/NVIDIA/AutoFA.git で取得し、AutoFAディレクトリに移動する。uv sync --python 3.12 --inexact を実行し、uv run --no-sync autofa で起動する。New analysisで分析を開始するか、Explore failure libraryで保存済み結果を閲覧する。

## 変更履歴

- 2026-12-25: 初回登録
