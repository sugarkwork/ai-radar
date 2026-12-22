---
name: "Open Image Prompts"
genre: "prompt-design"
url: "https://github.com/NanmiCoder/open-image-prompts"
repo: "NanmiCoder/open-image-prompts"
license: "MIT"
stars: 521
language: "Python"
created: "2026-07-23"
updated: "2026-12-22"
forks: 64
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 4444
archived: false
flags: ["unverified"]
risk_notes: "完全なローカル画像プレビューと検索にはGitHub Releasesからデータセットを取得する必要がある。画像パックを省略した場合は元画像URLへのフォールバックとなり、動画ファイルは配布パックに含まれない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Manorgw/status/2134215410266591269"]
fetched_at: "2026-12-22T09:34:40.276811+00:00"
---

# Open Image Prompts

## 出来ること

- 公式READMEによると、`img-gen-taste` は大まかな依頼からアートディレクションを組み立て、`img-gen-prompts` は出典を追えるプロンプトと画像の参照を検索してローカル比較ギャラリーを開く。公開データセットにはプロンプト、画像、翻訳、視覚ラベルが含まれる。作者投稿では2つのSkillを組み合わせ、視覚方向を決めて類似例を検索し、プロンプトをまとめると説明している。

## 目的・背景

- 画像生成時の視覚方向の整理と、実際の画像・プロンプトを参照するためのローカルファーストなアーカイブ。README掲載値では公開データセットに25,154件のソースプロンプトと41,386枚の画像がある。

## 依存関係

- READMEのセットアップ手順ではGitとNode.js 20.19+または22.12+を用意する。ランチャーは必要に応じてuvを導入し、Python環境とフロントエンド依存パッケージをセットアップする。Skillsの検索はベクトルDB、モデルのダウンロード、APIキー、Python依存関係を追加しないとREADMEに記載されている。

## 実行条件

- Skillを使う場合はリポジトリをチェックアウトし、`npm run data:pull` でデータベースと画像パックを取得する。DBのみなら `npm run data:pull:db`。`npm run status` で準備状態を確認できる。Windowsでは `start.bat` または互換Agent経由でSkillを使い、Pythonコマンドは `py -3` に置き換える案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitとNode.js 20.19+または22.12+を用意し、公式リポジトリをcloneして `cd open-image-prompts`。macOS/Linuxは `./start.sh`、Windowsは `start.bat` を実行する。Skillsのみ使う場合は `npx skills add NanmiCoder/open-image-prompts -g` でインストールし、リポジトリのルートで `npm run data:pull`、`OIP_REPO_ROOT` を設定して `npm run status` を実行する。検索例: `python3 skills/img-gen-prompts/scripts/oip.py search --intent "vintage city travel poster" --limit 5`。

## 変更履歴

- 2026-12-22: 初回登録
