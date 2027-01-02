---
name: "ComfyUI-VideoSequencer"
genre: "video-gen"
url: "https://github.com/hermankwan/ComfyUI-VideoSequencer"
repo: "hermankwan/ComfyUI-VideoSequencer"
license: "MIT"
stars: 4
language: "JavaScript"
created: "2026-12-24"
updated: "2027-01-02"
forks: 2
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 2033
archived: false
flags: ["unverified"]
risk_notes: "READMEには対応モデル名と機能の説明があるが、記載された環境での独立した動作確認は未実施。ComfyUIや各モデルの必要バージョン、詳細な実行条件は提供されたREADME本文では確認できない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/aiaicreate/status/2138911632252416074"]
fetched_at: "2027-01-02T09:25:54.837046+00:00"
---

# ComfyUI-VideoSequencer

## 出来ること

- ComfyUIで動画生成をクリップ単位に順次実行するカスタムノード。先頭フレーム、任意の末尾フレームまたは参照動画、プロンプト列を入力し、キュー実行、チェックポイント保存・再開、プレビュー、クリップ保存と結合を行う手順がREADMEに記載されている。READMEはWan、MiniMax H3、LTX、Hunyuan、FramePack、CogVideoXなどとの利用を挙げている。

## 目的・背景

- READMEによると、バッチ動画生成をクリップごとに進め、中断後に次の未完了クリップから再開するためのComfyUIノード群。ComfyUI-ImageSequencerをもとに派生したと記載されている。

## 依存関係

- READMEの例では、Wan 2.2 14BワークフローにComfyUI-GGUFとWan 2.2 14B GGUFペア、MiniMax H3ワークフローにFastVideo FastH3 8-stepとH3 encoder/VAEsが必要とされる。モデル不要のシーケンス例も記載されている。

## 実行条件

- ComfyUIのキャンバスで右クリックして「video/sequencer」を選ぶか、「VideoSeq」で検索する手順が記載されている。ComfyUIおよび各モデルの必要バージョン、OS、ハードウェア要件は提供されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、LoaderのIMAGEまたはSEQUENCEをQueuerのfirst_frameへ、LoaderのPROMPTSをpromptsへ接続し、Queuerの出力を動画モデルへ接続する。必要ならlast_frameまたはref_videoも接続し、モデル出力をViewerやSaverへ接続してQueuerの「Queue all」を押す。

## 変更履歴

- 2027-01-02: 初回登録
