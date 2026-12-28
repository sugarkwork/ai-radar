---
name: "realistic-portrait-video"
genre: "video-gen"
url: "https://github.com/liangdabiao/realistic-portrait-video"
repo: "liangdabiao/realistic-portrait-video"
license: "unknown"
stars: 96
language: "unknown"
created: "2026-12-03"
updated: "2026-12-03"
forks: 11
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 95
archived: false
flags: ["unverified"]
risk_notes: "効果の説明とテスト結果はREADME作者の報告で、独立した実測ではない。参照資料4件の本文、実行条件・依存関係の詳細は添付READMEだけでは確認できない。ライセンス欄はMITとの記載があるが、添付README以外の一次資料との照合は未実施。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/beautysheep1/status/2137412728998519048"]
fetched_at: "2026-12-28T08:19:01.305182+00:00"
---

# realistic-portrait-video

## 出来ること

- 人物写真やストーリーから、動画生成モデル向けの中国語プロンプトと生成パイプラインを組み立てるためのAgent Skill。単一の画像からの動画生成では、顔の特徴描写を抑えて動作や撮影可能な物理現象を記述し、フレームに合わせた時間軸を作る方法を示す。複数ショット短編では、キャラクター・場面・小道具の参照画像を分ける資産作成、分鏡プロンプト、音声・口型の記述、生成後の確認手順を扱う。

## 目的・背景

- READMEは、参照画像とテキストの競合による顔の変化、形容詞中心の指示による質感の不自然さ、等間隔の動作による機械的な印象、独立生成したショット間の連続性問題を課題として挙げる。顔は画像に任せてテキストでは動作を指定すること、時間点をフレームに合わせること、複数ショットを一続きの動画として生成することなどを提案している。これらの原因説明や効果はREADME作者の主張。

## 依存関係

- READMEによると本Skill自体にはスクリプトが含まれず、時間軸や分鏡の推論はLLMが行う。CLI操作はAgentがshellから実行する想定。ZCode、Claude Code等のAgent Skillとしての導入例と、任意のAIに参照資料と写真を渡す手動利用例が記載されている。

## 実行条件

- READMEは、フォルダをプロジェクトの`.agents/skills/`または`~/.agents/skills/`へ配置する方法を案内し、即夢、Seedance、可灵、Veo、Runway等を対象例に挙げる。具体的な各サービスの利用条件、CLIの導入方法や認証要件は添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. SkillフォルダをAgentのSkillディレクトリへ配置するか、`references/`内の資料と写真を任意のAIへ渡す。2. 写真から動画用プロンプトを作る場合は、顔の形状描写を避け、動作・時間軸・撮影条件を指定する。3. 複数ショット短編では、役柄・場面・小道具の参照資産を分け、分鏡プロンプトを作成する。4. 利用する動画生成サービスへプロンプトと参照画像を渡す。README内の生成例・効果は作者による報告で、独立検証は確認していない。

## 変更履歴

- 2026-12-28: 初回登録
