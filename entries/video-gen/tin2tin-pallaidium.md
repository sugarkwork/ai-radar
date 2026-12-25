---
name: "Pallaidium"
genre: "video-gen"
url: "https://github.com/tin2tin/Pallaidium"
flags: ["unverified"]
risk_notes: "Linuxは限定的なサポートと明記されている。VRAM要件はREADMEに6–16 GBと記載されているが、モデル別の必要量は提示部分では不明。"
repo: "tin2tin/Pallaidium"
stars: 1578
forks: 163
open_issues: 7
size_kb: 41616
language: "Python"
created: "2023-03-20"
updated: "2026-12-18"
archived: false
license: "GPL-3.0"
commits_30d: 14
commits_90d: 26
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123416000611643864"]
fetched_at: "2026-12-25T03:03:04.168197+00:00"
---

# Pallaidium

## 出来ること

- READMEでは、テキスト・画像・動画を入力とした画像、動画、テキスト、音声の生成を対応表で示している。テキストからの音声合成・音楽生成、ControlNet、OpenPose、Canny、LoRA、バッチ処理、非同期レンダーキューも掲載されている。生成物は指定ディレクトリに保存され、VSEの新しいチャンネルに追加されるという。

## 目的・背景

- BlenderのVideo Sequence Editorで映画の試作を進めるためのアドオン。作者は歌詞や場面説明から脚本とショットを作り、映像や音声を組み立て、生成結果から字幕を抽出して脚本を再構成する制作フローを説明している。

## 依存関係

- GitをPATHに追加して使用する。Python依存ライブラリはアドオン設定のInstall Dependenciesから導入する。READMEは必要に応じてMSVC、Visual C++ Redistributable、blender_pipを利用する手順も案内している。

## 実行条件

- READMEの要件はBlender 5.2以降、CUDA対応NVIDIA GPU、VRAM 6–16 GB、CUDA 12.8、空き容量20 GB以上。初回モデル実行時に5–30 GBのダウンロードが必要とされる。Windows向け情報があり、Linuxのサポートは限定的。既定ではローカル実行で、外部生成サーバーは任意で有効化できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitとBlender 5.2以降を用意し、Pallaidiumのmain.zipを取得する。
2. Preferences > Add-ons > InstallでZIPを選び、有効化する。
3. Install Dependenciesを実行し、READMEの指示に従ってPCを再起動する。
4. VSE > Sidebar > Generative AIを開き、Outputとモデルを選ぶ。
5. Promptsに入力するか、タイムラインのストリップを選んでInputをStripsに設定する。
6. パラメータを調整し、GenerateまたはGenerate from Stripsを押す。

## 変更履歴

- 2026-12-25: 初回登録
