---
name: "Memorilla for Gemma 4 on a Strix Halo"
genre: "rag"
url: "https://github.com/DataBassGit/Memorilla-Gemma4-StrixHalo"
repo: "DataBassGit/Memorilla-Gemma4-StrixHalo"
license: "unknown"
stars: 7
language: "Python"
created: "2026-11-10"
updated: "2026-11-24"
forks: 0
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 2678
archived: false
flags: ["unverified"]
risk_notes: "READMEの実験結果は作者による報告で、独立実測ではない。学習済みチェックポイントの最終エポックをStanfordの評価手順に沿って評価したと説明されているが、記載された実行環境での再現性は未確認。ライセンスはAPI情報でunknown。READMEの提供内容が途中で切れているため、依存関係・詳細な実行条件・最短の学習手順はこの資料から確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2120731824179605742"]
fetched_at: "2026-12-05T11:24:30.632936+00:00"
---

# Memorilla for Gemma 4 on a Strix Halo

## 出来ること

- 凍結した4bit量子化のGemma 4 26B-A4Bに、文書埋め込みと質問から作る16個のソフトトークンを入力前置し、文書コレクションを利用するMemorilla方式を試す移植プロジェクト。READMEでは8つのベンチマークすべてで、メモリなしの条件よりスコアが上がったと報告する一方、PV4・PMv2・PubMedQAでは誤った文書を使う条件でも同程度の改善があり、文書の寄与を確認できないと説明している。

## 目的・背景

- Stanford SNAPのMemorillaを、Qwen3-8B・4基のH100・全量の3段階学習データから、Gemma 4 26B-A4B・AMD Strix Halo 1台・各大規模学習データの10%に変更した条件で検証する独立プロジェクト。作者は、Strix Halo（Radeon 8060S、共有メモリ64GB、Windows ROCm）で学習したとREADMEに記載している。StanfordおよびGoogleとは無関係との注記がある。

## 依存関係

- README抜粋では、評価生成にplain transformersを使用し、vLLMは使用していないと説明されている。その他の依存関係は確認できない。

## 実行条件

- README記載の学習環境はAMD Strix Halo、Radeon 8060S、共有メモリ64GB、Windows ROCm。報告値はStage 3最終エポックのチェックポイントを対象に、ベンチマークごとのプロンプト、greedy decoding、Stanfordのメトリクスコードで評価した結果。各ベンチマーク500行（TriviaQA 500行、PubMedQA 100行はテストセット全体）と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 生成済みの行別回答を再採点するコマンドとして、READMEは `python stanford_eval_gemma4.py score --output_dir results\stanford_ep04` を掲載している。新たな生成や学習の手順は、提供されたREADME抜粋から確認できない。

## 変更履歴

- 2026-12-05: 初回登録
