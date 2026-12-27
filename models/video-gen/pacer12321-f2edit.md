---
name: "F²Edit"
genre: "video-gen"
url: "https://huggingface.co/pacer12321/F2Edit"
model: "pacer12321/F2Edit"
license: "other"
flags: ["unverified"]
risk_notes: "公開ページの記載を確認したもので、手順の実機再現性は未確認。利用前にMiniMax H3 Community License Agreementの制限を確認すること。"
downloads: 77
likes: 10
created: "2026-12-08"
updated: "2026-12-13"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131223959744004532"]
fetched_at: "2026-12-27T21:01:50Z"
---

# F²Edit

## 出来ること

- 動画をテキスト指示で編集するための重み。配布ページでは、動画を17フレーム単位で処理し、姿勢・形状・表情などの構造編集や外観編集を行うと説明されている。

## 目的・背景

- MiniMax-H3を基盤に、未来のチャンクを参照せず動画をストリーミング編集する研究プロジェクト。論文・比較結果・速度の数値は配布者が掲載した説明であり、独立した実測としては確認していない。

## 収録ファイル

- `f2edit.pt`（1.3 GB）と`config.json`。ページによると、重みは単体で動作する完全なモデルではなく、MiniMax-H3 Ref2VA、OpenVDNの8-step weights、RAVEN streaming LoRAの上で使う。

## 実行条件

- ページ記載の開発環境はA100 GPU 80 GBを2基。`ffmpeg`と`ffprobe`が必要で、指示文の書き換えにはvLLMを使う。OpenVDN由来のbackbone定義とパッチ済みDiffusers、およびそのREADMEに示されたPyTorch等のパッケージが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのQuick startでは、F2EditリポジトリとOpenVDNリポジトリを取得し、OpenVDNをcommit `1dc52dd`に切り替えてセットアップ、requirementsを導入する手順を案内。続いてMiniMax-H3 Ref2VA、OpenVDNの8-step weights、RAVEN streaming LoRA、F²Editの重みと設定を各配布先から取得し、Ref2VAをDiffusers形式へ変換する。動画編集は `python edit.py --video input.mp4 --out edited.mp4 --instruction "..."` の形式。詳細と利用制限は配布ページのQuick startを参照。

## 変更履歴

- 2026-12-27: 初回登録
