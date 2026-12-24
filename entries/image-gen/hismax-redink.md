---
name: "RedInk"
genre: "image-gen"
url: "https://github.com/HisMax/RedInk"
repo: "HisMax/RedInk"
license: "unknown"
stars: 5835
language: "Python"
created: "2025-11-25"
updated: "2026-11-27"
forks: 1069
open_issues: 22
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 28091
archived: false
flags: ["unverified"]
risk_notes: "READMEのライセンスバッジはCC BY-NC-SA 4.0を示す一方、取得済みのリポジトリメタデータではライセンスがunknown。適用条件は確定できない。READMEはAPIキーの設定を求めるが、各APIの料金・利用枠は記載されていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133899579523481820"]
fetched_at: "2026-12-24T06:30:52.399830+00:00"
---

# RedInk

## 出来ること

- READMEによると、1文から投稿向けの画像とテキストを作成する。アウトラインを生成してページごとの内容を編集し、カバー画像と複数の本文画像を生成できる。画像生成は既定で最大15ページの並列処理に対応すると説明されているが、API側が対応しない場合は並列度を下げるよう案内されている。

## 目的・背景

- READMEは、統一感のあるスタイルと正確な文字を含むソーシャルメディア用カバー・投稿画像の作成を用途として紹介している。品質に関する説明は作者側の記載で、独立検証はない。

## 依存関係

- README記載の構成は、バックエンドがPython 3.11+、Flask、uv、Gemini 3およびNano Banana Pro。フロントエンドはVue 3、TypeScript、Vite、Pinia。ローカル開発にはNode.js 18+、pnpmも必要。APIサービスのキーを設定する。

## 実行条件

- Docker利用時はREADME掲載の `docker run -d -p 12398:12398 -v ./history:/app/history -v ./output:/app/output histonemax/redink:latest` で起動し、Web UIのSettingsでAPIキーを設定する。ローカル開発ではREADMEにPython 3.11+、Node.js 18+、pnpm、uvを前提として、依存関係を導入して起動する手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerの場合、README掲載のコマンドでコンテナを起動し、Web UIのSettingsからテキスト生成・画像生成APIを設定する。ローカルの場合はリポジトリをcloneし、設定テンプレートをコピーしてAPIキー等を設定、`uv sync` と `frontend` ディレクトリでの `pnpm install` を実行してから起動する。

## 変更履歴

- 2026-12-24: 初回登録
