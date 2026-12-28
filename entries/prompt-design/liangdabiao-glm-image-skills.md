---
name: "glm-image-skills"
genre: "prompt-design"
url: "https://github.com/liangdabiao/glm-image-skills"
repo: "liangdabiao/glm-image-skills"
license: "unknown"
stars: 293
language: "Python"
created: "2026-12-05"
updated: "2026-12-13"
forks: 54
open_issues: 0
commits_30d: 24
commit_cadence: "daily"
commits_90d: 24
size_kb: 52706
archived: false
flags: ["unverified"]
risk_notes: "READMEの「出版级」「通常2輪内收敛」などの品質・収束に関する記述は作者の説明で、独立した検証結果ではない。リポジトリはコード部分をMITと記載しているが、GitHub API上のlicenseはunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/fhwofjow51260/status/2130644235951231025"]
fetched_at: "2026-12-28T12:48:17.867735+00:00"
---

# glm-image-skills

## 出来ること

- 3つのSkillを提供する。写真視覚分析は写真またはイラスト1枚から3840×2160の分析板を作成し、画像風格蒸留は同じ風格の参考画像1〜3枚から4800×3200の蒸留板と風格档案を作成する。風格動画制作は蒸留済みの風格と物語から3:4縦版の短編動画用カット割りを作成する。READMEでは、画像上の注釈、構図・光影・色彩分析、風格プロンプトなどの出力要素を説明している。

## 目的・背景

- 画像をモデルに分析させ、レイアウト、取色、切り抜き、分析板の描画をスクリプトで行う構成。READMEによると、元画像の画素をそのまま配置し、色値は画像からサンプリングする設計で、生図モデルによる分析板の再描画を避ける。

## 依存関係

- README記載の共通依存関係はPython 3.9以上、Pillow、numpy。写真視覚分析では、より整った線画のためopencv-pythonを追加できる。フォントはNoto Sans / Serif SCを優先し、次に微软雅黑、苹方を挙げている。

## 実行条件

- `.agents/skills/` ディレクトリをサポートするAgent環境向け。Skillフォルダをプロジェクトまたはユーザーの `.agents/skills/` に配置して使う。READMEはGLMなど視覚理解機能を持つ大規模モデル向けと説明するが、モデル別の互換性や必要なアカウント条件は明記していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`pip install pillow numpy opencv-python` で依存関係を導入し、3つのSkillフォルダを対象プロジェクトの `.agents/skills/` にコピーする。導入後、画像を添えて分析を依頼する、同種風格の参考画像1〜3枚を添えて蒸留を依頼する、風格档案を使って短編動画の作成を依頼する。

## 変更履歴

- 2026-12-28: 初回登録
