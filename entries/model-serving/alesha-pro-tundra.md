---
name: "Tundra"
genre: "model-serving"
url: "https://github.com/alesha-pro/Tundra"
repo: "alesha-pro/Tundra"
license: "MIT"
stars: 463
language: "C++"
created: "2026-12-26"
updated: "2026-12-31"
forks: 62
open_issues: 57
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 202195
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はRTX 3090でQwen4-35B-A3BをDFlash-2なし／ありで189→359 tok/sとするが、READMEはLinuxリリースで177／238 tok/sと記載。投稿はMuse Glimmer 1.5 30Bを420〜455 tok/sとするが、提示されたREADME本文に対応する速度値は確認できない。 投稿記載のRTX 3090での速度はREADME記載の値と異なります。READMEはQwen4-35B-A3BのLinuxリリースでDFlash-2あり238 tok/s、なし177 tok/sとしています。Muse Glimmer 1.5 30BについてREADMEはLinux上のSM86ランナー手順とWindows ZIPに同ランナーがないことを記載していますが、投稿の420〜455 tok/sを裏付ける値は提示されたREADME本文では確認できません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/rS_alonewolf/status/2137896435425358210"]
fetched_at: "2026-12-31T16:31:05.579285+00:00"
---

# Tundra

## 出来ること

- READMEでは、NVIDIA Ampere向けLLM推論エンジンとして紹介されています。対応モデル例としてQwen4-35B-A3B、Meta Muse-Glimmer 1.5 30B、Qwen3.8-Flash-Nextなどが掲載され、対応モデルではWebUIおよびOpenAI・Anthropic APIでの提供機能が説明されています。

## 目的・背景

- READMEはAmpere向け推論を主眼に掲げています。Qwen4-35B-A3Bについて、1枚のRTX 3090での利用例とFROSTプロファイル、キャッシュ設定、DFlash-2の測定例を掲載しています。

## 依存関係

- READMEに記載されたLinux導入ではPython 3.10以降、CUDA 12.8ランタイムライブラリ、libgomp1、libssl3が必要です。Windows導入ではPython仮想環境とrequirements.txtのインストール手順が記載されています。

## 実行条件

- README記載の配布バイナリはLinux x86_64（Ubuntu 22.04以降または同等、glibc 2.34以降）とWindows 10/11 x64向けです。NVIDIA Ampere sm_86を開始条件としており、A100ではsm_80向けビルド案内を参照するよう記載されています。CUDA 12.8が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- LinuxではREADME掲載のv0.3.0アーカイブを取得・展開し、Python仮想環境を作成してrequirements.txtとhuggingface_hubをインストールします。Qwen4の例では `python configs/prepare.py qwen4 --quick-start` でモデル準備とサーバー起動を行います。

## 変更履歴

- 2026-12-31: 初回登録
