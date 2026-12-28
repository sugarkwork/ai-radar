---
name: "Nano Banana 2 Skill"
genre: "image-gen"
url: "https://github.com/kingbootoshi/nano-banana-2-skill"
repo: "kingbootoshi/nano-banana-2-skill"
license: "MIT"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はこのリポジトリが「Nano Banana 3利用者向け」で、ステッカーやロゴを「どこにでも置ける」と紹介する。一方、対象READMEはNano Banana 2 Skillとし、Gemini 3.1 Flash Image Previewを既定モデルとして記載し、対応機能として解像度・縦横比・参照画像編集・スタイル変換・透過モードを挙げている。ステッカーやロゴをどこにでも配置できる機能はREADMEに記載されていない。 投稿の「無料」はREADME記載の生成費用と区別が必要。README記載の生成費用が現行料金と一致するかは未確認。"
stars: 429
forks: 51
open_issues: 6
size_kb: 39
language: "TypeScript"
created: "2026-02-24"
updated: "2026-10-31"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/flxrnc/status/2131124404356546573"]
fetched_at: "2026-12-28T02:11:19.457486+00:00"
---

# Nano Banana 2 Skill

## 出来ること

- READMEによると、Gemini系モデルを使って画像を生成し、解像度・縦横比・出力先を指定できる。参照画像を使った編集やスタイル変換、緑背景を生成してFFmpegで透過処理するモードも案内されている。Claude Code用スキルとしての利用方法も記載されている。

## 目的・背景

- 画像生成をコマンドラインから行い、CLIとしてもClaude Codeのスキルとしても使うためのリポジトリ。

## 依存関係

- READMEの導入要件はBun。透過モードにはFFmpegとImageMagickが必要とされている。

## 実行条件

- READMEの手順ではGemini APIキーを設定してCLIを実行する。APIキーは引数、環境変数、.envファイルなどから設定できると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: リポジトリをcloneし、ディレクトリ内で bun install、bun link を実行する。Gemini APIキーを設定後、nano-banana "プロンプト" の形式で画像を生成する。

## 変更履歴

- 2026-12-28: 初回登録
