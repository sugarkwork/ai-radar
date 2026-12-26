---
name: "Maestro"
genre: "video-gen"
url: "https://github.com/Blizaine/Maestro"
repo: "Blizaine/Maestro"
license: "unknown"
stars: 1162
language: "Python"
created: "2026-07-08"
updated: "2026-12-21"
forks: 229
open_issues: 84
commits_30d: 20
commit_cadence: "daily"
commits_90d: 100
size_kb: 41325
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は「一切本机运算、不联网、不上传、不订阅」と断定していますが、READMEは外部AIサービスとリモート接続を任意機能として記載し、モデルは初回使用時にダウンロードされるとしています。オフラインで全機能が使えるとの投稿主張はREADMEでは確認できません。 投稿は「一切ローカル・オフライン・無登録」と述べていますが、READMEでは外部AIサービスやリモート接続は任意とされ、モデルは初回使用時にダウンロードされます。オフライン利用の条件や全機能の利用条件はREADMEから確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2132240900570939489"]
fetched_at: "2026-12-26T21:50:45.701749+00:00"
---

# Maestro

## 出来ること

- Studioでテキストや参照素材から動画・画像・音声を生成し、Directorで音楽ビデオや短編のショット計画、参照画像・キーフレームの準備、クリップ生成を行い、Editorでトリミング、トランジション、速度調整、音量、タイトルを編集できます。対応する入力や編集機能はモデルとハードウェアに依存します。

## 目的・背景

- READMEは、生成機能とLLMによる制作ワークフロー、複数トラックの非破壊編集をまとめたローカルAI制作環境と説明しています。ローカルモデルの利用に加え、外部AIサービスやプライベートなリモートアクセスも任意で利用できるとしています。

## 依存関係

- READMEに記載されたローカルインストール条件はWindowsまたはLinuxとNVIDIA GPUです。ComfyUI連携は任意で、ComfyUIとそのカスタムノードは別途管理します。

## 実行条件

- Macではローカルインストールではなく、ブラウザーからのリモート接続またはMCPエージェント利用が案内されています。モデルやLoRAのライセンス、モデル別の条件はガイドを参照するようREADMEに記載があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEではPinokioのランチャーからインストールし、UIでStudio、Director、Editorを利用する流れが案内されています。DirectorはAutoモードで制作全体を進めるか、Manualモードで各段階を確認できます。詳細はREADME掲載の各ガイドを参照してください。

## 変更履歴

- 2026-12-26: 初回登録
