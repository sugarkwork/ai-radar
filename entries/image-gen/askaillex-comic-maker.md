---
name: "comic-maker"
genre: "image-gen"
url: "https://github.com/AskAillex/comic-maker"
repo: "AskAillex/comic-maker"
license: "MIT"
stars: 11
language: "Python"
created: "2026-07-16"
updated: "2026-07-21"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 7048
archived: false
flags: ["unverified"]
risk_notes: "READMEは「Actively developing」としており、API・プロンプト・レイアウトは開発中と説明されています。記載内容の実用性や再現性は独立確認していません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2124187584481915139"]
fetched_at: "2026-12-26T15:45:52.135400+00:00"
---

# comic-maker

## 出来ること

- 物語のアイデアから、ローカルLLMで脚本・登場人物・ページとコマの内容を作り、ComfyUIでコマ画像を生成します。PILコンポジターでページを組み立て、吹き出し、効果音、斜めのコマ境界、1ページ目のタイトル帯を加え、CBZに出力する構成です。キャラクターの見た目を説明文とseed familyで揃える方法もREADMEに記載されています。これらはREADMEに記載された機能・設計の説明で、独立した動作確認はしていません。

## 目的・背景

- 一文のアイデアから、ローカル環境で漫画を作成するプロジェクトとして説明されています。READMEは開発中の初期版で、API・プロンプト・レイアウトが今後改善される見込みとしています。

## 依存関係

- README記載の前提はPython 3.10以上とpillow、Ollama上の任意のチャットモデル、z-image turboチェックポイントを備えたComfyUIです。ComfyUIのモデルは`comfy_gen`を編集して別のモデルに変更できるとの説明があります。

## 実行条件

- READMEではローカルモデルを使う構成と説明されています。設定用環境変数は`COMIC_ROOT`、`OLLAMA_URL`、`COMFY_URL`、`COMIC_FONTS`です。実行環境での動作は独立確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`python comicify.py new "a lighthouse keeper discovers the fog is singing" --style noir --pages 2`で作成を開始し、続けて`python comicify.py all a_lighthouse_keeper_discovers_th`を実行します。処理段階は`script`、`panels`、`assemble`に分かれ、`script.json`を手動編集してから後続段階を実行する方法も記載されています。

## 変更履歴

- 2026-12-26: 初回登録
