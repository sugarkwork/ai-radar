---
name: "img2live2d-skill"
genre: "coding-agent"
url: "https://github.com/youngstudent2/img2live2d-skill"
repo: "youngstudent2/img2live2d-skill"
license: "MIT"
stars: 49
language: "JavaScript"
created: "2026-12-12"
updated: "2026-12-15"
forks: 3
open_issues: 0
commits_30d: 21
commit_cadence: "daily"
commits_90d: 21
size_kb: 428451
archived: false
flags: ["unverified"]
risk_notes: "新規モデル作成にはNano Banana 3を画像編集に使えるAntigravityアカウントまたは対応APIが必要。Skill自体にモデル利用権限・APIキー・利用枠は含まれない。READMEは、CLI導入後に4種の助手の対応ディレクトリに配置されたことは確認したが、各クライアントで制作用途全体を実行したわけではないと記載。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/dextune/status/2132770136927195377"]
fetched_at: "2026-12-16T15:14:21.095416+00:00"
---

# img2live2d-skill

## 出来ること

- 一枚のキャラクター立ち絵から、AI助手が画像を分解し、隠れた領域を補って、頭部の向き・まばたき・表情変化を付けるためのSkill。中断後の補画作業を再開し、承認済み素材を再利用できるとREADMEは説明している。PSD、Web Studio、VTube Studio向けの出力例が案内されている。

## 目的・背景

- 立ち絵から動くLive2Dモデルを作る作業をAI助手に指示し、素材分解から補画、動作確認、書き出しまで進めることを目的とする。README記載の機能・効果は作者側の説明であり、独立実測の結果ではない。

## 依存関係

- README記載の導入要件はGitとNode.js 22.20.0以上。補画を含む新規モデル作成には、Nano Banana 3で画像編集できるAntigravity、または同機能を提供するAPIをAI助手に接続する必要がある。READMEではツールにNode.js 22以上とPythonが必要で、テスト環境はPython 3.10とされている。Skillにモデル権限、APIキー、利用枠は含まれない。

## 実行条件

- READMEの手順では、プロジェクトディレクトリで `npx skills@1.11.0 add youngstudent2/img2live2d-skill/skills/img2live2d` を実行し、利用するAI助手を選ぶ。画像編集とコマンド実行ができる助手で新しい会話を開き、立ち絵のファイル名を指定してSkillを使うよう依頼する。例として半身プレビュー、頭部回転・まばたき・笑顔の試行、確認後のVTube Studioモデル書き出しを指示する。ダウンロード量が大きい場合やGit取得がタイムアウトする場合は、README記載のZIPインストール方法がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitとNode.js 22.20.0以上を用意する。2. プロジェクトディレクトリで `npx skills@1.11.0 add youngstudent2/img2live2d-skill/skills/img2live2d` を実行し、助手を選択する。3. Nano Banana 3対応の画像編集環境を用意する。4. 画像編集とコマンド実行ができる助手の会話で、例えば「用 img2live2d 把「立绘.png」做成 Live2D。保留原画风格，先做半身预览。试一下转头、眨眼和微笑。确认后再导出 VTube Studio 模型包。」と依頼する。これはREADMEに掲載された利用例であり、独立した実行検証ではない。

## 変更履歴

- 2026-12-16: 初回登録
