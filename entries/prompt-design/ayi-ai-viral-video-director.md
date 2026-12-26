---
name: "Viral Video Director · 爆款视频逆向导演 Skill"
genre: "prompt-design"
url: "https://github.com/ayi-ai/viral-video-director"
repo: "ayi-ai/viral-video-director"
license: "MIT"
stars: 15
language: "unknown"
created: "2026-12-25"
updated: "2026-12-25"
forks: 2
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 6022
archived: false
flags: ["unverified"]
risk_notes: "READMEの成片品質と費用（20秒・四鏡・$2.30）は作者の実測報告で、独立検証は確認できていない。実用性・再現性は未確認。README記載の推奨モデル名や挙動も本調査では独立確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/studio_yebisu/status/2136487437002330261"]
fetched_at: "2026-12-26T05:32:04.150583+00:00"
---

# Viral Video Director · 爆款视频逆向导演 Skill

## 出来ること

- 15〜30秒の動画を入力し、映像・音声の特徴を分解するプロンプトと、その分析から汎用の`SKILL.md`を作成するプロンプトを提供。READMEは、作成したSkillを使って4枚の首フレーム用画像プロンプトと、各50語以下の4本分の動画・音響指示を生成する手順も説明している。

## 目的・背景

- READMEは、動画生成時の試行錯誤やショット間の被写体の不一致を減らすため、既存動画の分析結果を再利用可能なAIディレクターSkillにまとめる目的を掲げている。これらの効果は作者の説明であり、独立検証は未確認。

## 依存関係

- READMEはClaude Code、Codex、Cursor、AntigravityでのSkill導入、およびCherry Studioや一般的なLLMチャット画面への手動貼り付けを案内。動画・画像生成などの推奨モデル名も掲載しているが、個別モデルの提供状況や利用条件は未確認。

## 実行条件

- README記載の導入方法は`npx skills add ayi-ai/viral-video-director`またはGit clone。手動利用では`SKILL.md`をコピーし、助手のシステムプロンプト欄などに貼り付ける。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add ayi-ai/viral-video-director`で対応エージェントに導入するか、`SKILL.md`をコピーしてLLMのシステムプロンプトに貼り付ける。2. 15〜30秒の参照動画をPrompt 1で分析し、Prompt 2で専用`SKILL.md`にまとめる。3. 商品や物語のテーマを入力し、首フレーム用画像プロンプト4本と、各50語以下の動画指示4本を作成する。4. READMEの例では、首尾フレーム方式と音声生成を使い、4本の5秒クリップとして出力する。

## 変更履歴

- 2026-12-26: 初回登録
