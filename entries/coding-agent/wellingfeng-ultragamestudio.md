---
name: "UltraGameStudio"
genre: "coding-agent"
url: "https://github.com/wellingfeng/UltraGameStudio"
flags: ["unverified"]
risk_notes: "生成には設定済みプロバイダーが必要。外部サービスの料金・利用上限は添付READMEの範囲では確定できない。"
repo: "wellingfeng/UltraGameStudio"
stars: 393
forks: 45
open_issues: 2
size_kb: 230472
language: "TypeScript"
created: "2026-05-30"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 26
commits_90d: 44
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/k6qnbd/status/2134538479707234805"]
fetched_at: "2026-12-21T07:53:34.703310+00:00"
---

# UltraGameStudio

## 出来ること

- READMEによると、Unity・Unreal・Godot・Web向けのコード作成、調査、テスト支援を同じチャットで扱う。画像は /image、スプライトは /sprite、動画は /video、ComfyUIの編集可能なグラフは /comfyui-mode-start で生成モードに入る。3Dモデル、音楽、音声の生成モードも記載されている。

## 目的・背景

- ゲーム開発ではコードと素材制作を並行して扱う必要がある。作者は、素材生成とコード編集の履歴をまとめ、40以上の専門役割をタスクに応じて利用する設計を説明している。生成品質や費用削減の程度は独立確認していない。

## 依存関係

- READMEにTauri 2.11、React 18、TypeScript 5.6、Vite 5.4の記載がある。生成処理は設定したプロバイダーを経由する。

## 実行条件

- 設定画面で対象エンジンと専門役割を選択する。READMEはリモートプロバイダーとOllama、LM Studio、llama.cppなどのローカル実行環境を挙げている。OSと最低ランタイムバージョンは添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 投稿者の手順は、リポジトリをクローンし、app ディレクトリで npm install、npm run dev を実行するというもの。READMEに従い、設定画面でエンジンを選び、生成時はプロバイダーを設定する。チャットで /image などを入力し、対応する *-mode-end コマンドでモードを終了する。

## 変更履歴

- 2026-12-22: 初回登録
