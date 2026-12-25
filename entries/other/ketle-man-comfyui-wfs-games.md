---
name: "ComfyUI-WFS-Games"
genre: "other"
url: "https://github.com/ketle-man/ComfyUI-WFS-Games"
repo: "ketle-man/ComfyUI-WFS-Games"
license: "MIT"
stars: 0
language: "JavaScript"
created: "2026-11-17"
updated: "2026-12-06"
forks: 1
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 36
size_kb: 44208
archived: false
flags: ["unverified"]
risk_notes: "READMEにはComfyUI Workflow Studioへの依存が示されているが、必要なバージョン、導入手順、その他の実行条件は提示された範囲では確認できない。READMEはexperimentalと記載。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/kitou_yu/status/2123665656340230457"]
fetched_at: "2026-12-25T14:35:15.591181+00:00"
---

# ComfyUI-WFS-Games

## 出来ること

- ComfyUI Workflow StudioにGameタブを追加し、複数のゲームを遊べるようにするパック。ゲームのクリアやプレイ内容に応じたプロンプトを使い、Workflow Studioで画像を生成する。READMEにはシューティング、レース、タイピング、テニスなどのゲームが掲載されている。Prompt Typerは英語・日本語・中国語を選択でき、日本語と中国語はIMEで入力する。

## 目的・背景

- READMEでは、ゲームを遊び、獲得したプロンプトで画像を生成するComfyUI Workflow Studio向けの実験的なゲームパックとして説明されている。

## 依存関係

- ComfyUI Workflow Studio向け。パックはComfyUIノードを追加せず、ゲームのmanifest、スクリプト、アセットを提供するとREADMEに記載されている。

## 実行条件

- ComfyUI Workflow Studioでの利用を想定。READMEにはWorkflow Studioの必要バージョンや、その他の実行条件は記載されていない。Prompt Typerの日本語・中国語プロンプトは、それらの言語を理解する画像モデルが必要で、READMEは既定のSDXLワークフローでは主に対応しないと説明している。

対応言語: Prompt Typerの入力言語は英語・日本語・中国語。日本語・中国語はIMEを使い、確定した文字をプロンプトに利用する。画像生成側の理解はモデルに依存し、READMEは既定のSDXLワークフローが主に対応しないと説明。（出典: https://github.com/ketle-man/ComfyUI-WFS-Games）
日本語対応: Prompt Typerの入力言語として日本語に対応。IMEで入力・確定した文字をプロンプトに使う。生成画像の日本語理解には対応モデルが必要で、READMEによると既定のSDXLワークフローは主に対応しない。（出典: https://github.com/ketle-man/ComfyUI-WFS-Games）

## 最短手順

- READMEに従い、このパックをComfyUI Workflow Studioに導入するとGameタブが表示される。ゲームをプレイし、ゲーム内で獲得したプロンプトを使って画像を生成する。具体的な導入コマンドや手順は提示されたREADME範囲に記載されていない。

## 変更履歴

- 2026-12-25: 初回登録
