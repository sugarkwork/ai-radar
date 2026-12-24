---
name: "Logo Generator"
genre: "coding-agent"
url: "https://github.com/op7418/logo-generator-skill"
flags: ["unverified"]
risk_notes: "6種類以上のSVG案や展示画像の生成などはREADMEに記載された作者の説明で、独立した実行確認はない。実用性・再現性は未確認。READMEはMIT Licenseと記載しているが、GitHub APIのライセンス情報はunknown。 GitHub APIでライセンスを確認できていません。"
repo: "op7418/logo-generator-skill"
stars: 2473
forks: 187
open_issues: 4
size_kb: 55
language: "HTML"
created: "2026-04-15"
updated: "2026-04-15"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2136010237555724514"]
fetched_at: "2026-12-24T14:51:59.047112+00:00"
---

# Logo Generator

## 出来ること

- READMEによると、製品名や特徴をもとに幾何学的なSVGロゴ案を複数作り、各案のデザイン理由を示す。点のパターン、線、混合構成に対応すると説明されている。また、12種類の背景スタイルによる展示用画像や、インタラクティブなHTMLプレビューを作る機能も記載されている。これらはREADME上の機能説明であり、独立した動作確認はない。

## 目的・背景

- 製品ロゴの初期案を素早く作り、複数の方向性を比較して調整するためのClaude Codeスキル。READMEでは、スタートアップ、開発者、デザイナー、プロダクトチームを用途として挙げている。

## 依存関係

- README記載の依存パッケージは google-genai、python-dotenv、cairosvg、Pillow。展示画像の生成にはGemini APIキーが必要とされ、公式Google Gemini APIの設定例としてモデル名 gemini-3.1-flash-image-preview が示されている。

## 実行条件

- READMEはPython 3.8以上を要求し、Claude Codeのスキルディレクトリへの配置と依存パッケージのインストールを案内している。Gemini APIを使う展示画像生成にはAPIキーを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add https://github.com/op7418/logo-generator-skill.git` でスキルを追加する。2. スキルのディレクトリで `pip install -r requirements.txt` を実行する。3. `.env.example` を `.env` にコピーして `GEMINI_API_KEY` を設定する。4. Claude Codeを再起動し、`/logo-generator` を入力する。利用時は製品名を伝え、業界・コンセプト・デザイン希望を指定して案を確認し、選択した案を調整する。

## 変更履歴

- 2026-12-24: 初回登録
