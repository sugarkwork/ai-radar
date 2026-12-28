---
name: "Alight"
genre: "3d-motion"
url: "https://github.com/harslan/alight"
repo: "harslan/alight"
license: "MIT"
stars: 7
language: "TypeScript"
created: "2026-12-08"
updated: "2026-12-09"
forks: 1
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 6100
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・描画性能・出力結果は独立に動作確認していない。Gemini API利用時のモデル提供条件や料金、各依存パッケージのバージョンはREADMEから確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130565611592048762"]
fetched_at: "2026-12-28T18:29:11.257933+00:00"
---

# Alight

## 出来ること

- READMEによると、PNG・JPG・WEBP画像から法線、相対深度、アニメーションや発光に使うRGBマスクを生成し、Three.jsのシェーダーで照明、影、視差、発光を調整できます。照明プリセット、法線・深度・マスクの表示、6秒のWebM書き出し機能も記載されています。

## 目的・背景

- 絵画、イラスト、写真などの平面画像を、ブラウザー上で照明や視差を調整できる2.5Dシーンとして扱うことを目的とする、とREADMEに記載されています。

## 依存関係

- READMEに記載された構成は、FastAPIバックエンドとVite・React・TypeScript・Tailwind CSS・Three.jsのフロントエンドです。Gemini API利用時はGEMINI_API_KEYを設定します。依存パッケージのバージョンはREADMEに記載されていません。

## 実行条件

- READMEの手順は、backendで`pip install -r requirements.txt`後に`uvicorn main:app --reload --port 8000`を実行し、frontendで`npm install`と`npm run dev`を実行するものです。APIキーなしのMock Modeも記載されています。必要なPython・Node.jsのバージョンはREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、README記載のbackendとfrontendそれぞれの依存関係をインストールして起動します。Gemini APIを使う場合は`.env`にGEMINI_API_KEYを設定し、キーなしで試す場合はMock Modeを利用します。起動後、画像を読み込んで照明や各種コントロールを操作し、必要に応じてWebMを書き出します。

## 変更履歴

- 2026-12-28: 初回登録
