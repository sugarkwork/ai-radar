---
name: "Locally Uncensored"
genre: "model-serving"
url: "https://github.com/PurpleDoubleD/locally-uncensored"
repo: "PurpleDoubleD/locally-uncensored"
license: "AGPL-3.0"
stars: 4906
language: "TypeScript"
created: "2026-03-24"
updated: "2026-12-02"
forks: 792
open_issues: 36
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 76777
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能・対応機能・リリースごとの動作状況は独立に検証していません。READMEはチャットが多くのPCで8 GB RAMから動くとし、画像生成には6–8 GB VRAM、より大きな動画モデルには12 GB以上を目安として記載しています。macOS版はベータで、1台での動作実績と一部機能の未確認事項が明記されています。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/diamai_/status/2128879683936690184"]
fetched_at: "2026-12-05T08:32:48.230633+00:00"
---

# Locally Uncensored

## 出来ること

- 公式READMEは、チャット、コーディングエージェント、画像・動画生成を備えたデスクトップ向けローカルAIアプリと説明しています。ローカルモードでは自分のマシン上で動作し、アカウント不要とされています。Androidアプリについては、対応する端末でのオンデバイス実行、文書への質問、PC上のLUへの接続も説明されています。

## 目的・背景

- READMEは、ターミナル、Docker、設定ファイルを使わずにローカルAIを始めたい利用者向けとして紹介しています。投稿者は「拒否なし」「検閲なし」と主張していますが、READMEの記載からその性質を確認できないため、検証済みの機能としては扱っていません。

## 依存関係

- READMEによると、初回起動ウィザードが既に動作中のAIエンジンを探し、見つからなければワンクリックでインストールします。画像・動画生成用のComfyUIについても同様と説明しています。READMEの抜粋では具体的な依存バージョンは確認できません。

## 実行条件

- README記載の配布対象は、Windows 10/11、Apple Silicon搭載macOS 14以降、Linux、Android 7.0以降のarm64です。目安としてチャットはRAM 8 GB、画像生成はVRAM 6–8 GB、大きな動画モデルはVRAM 12 GB以上とされています。macOSはベータで、Intel Macは非対応と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの「Three steps」では、(1) 対応する配布物をインストールして起動し、初回ウィザードでAIエンジンとComfyUIを用意する、(2) モデルマネージャーからハードウェアに合うモデルを選ぶ、(3) アプリで使い始める、という流れです。

## 変更履歴

- 2026-12-05: 初回登録
