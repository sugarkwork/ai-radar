---
name: "BlendClone"
genre: "3d-motion"
url: "https://github.com/blixvip/BlendClone"
repo: "blixvip/BlendClone"
license: "MIT"
stars: 66
language: "Python"
created: "2026-11-05"
updated: "2026-12-25"
forks: 7
open_issues: 19
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 34
size_kb: 20858
archived: false
flags: ["unverified"]
risk_notes: "READMEではWindowsを要件として挙げ、macOS/Linuxは未テストとしています。Codex CLIとChatGPTアカウントが必要と記載されています。READMEにある機能・品質の説明は作者側の記述で、独立した動作確認や再現性の確認はしていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131464038001328253"]
fetched_at: "2026-12-27T15:32:14.792794+00:00"
---

# BlendClone

## 出来ること

- 動画のリンクまたはローカル動画を読み込み、指定区間のフレームを時刻付きでサンプリングします。READMEによると、AIプランナーが形状、素材、カメラ、照明、カット、アニメーションを含むシーンJSONを作り、検証後にBlenderのネイティブオブジェクトやキーフレームへコンパイルします。参照動画との比較、自然言語での修正指示、編集可能な.blendや動画の書き出しにも対応すると説明されています。

## 目的・背景

- 参照動画をもとに、Blender内で確認・編集できるシーンを作るツールです。READMEでは、モデルが書いたPythonコードは実行せず、検証済みのシーンJSONをリポジトリ内のコンパイラがBlenderオブジェクトへ変換すると説明しています。機能や比較スコアに関する記述はREADMEの作者側の説明であり、独立検証済みの結果ではありません。

## 依存関係

- README記載の要件はPython 3.12、Blender 5.1以降、FFmpeg/ffprobe、Codex CLIです。プランナーにはCodex CLIをChatGPTアカウントでログインして使うと記載されています。

## 実行条件

- READMEのQuick startはWindows向けのPowerShell手順です。Windowsを要件に挙げ、macOS/Linuxは未テストとしています。`start.ps1`による起動方法と、Python仮想環境・依存関係のインストール・uvicorn起動による手動手順が掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.12、Blender 5.1以降、FFmpeg/ffprobe、Codex CLIを用意し、Codex CLIをChatGPTアカウントでログインします。
2. リポジトリのREADMEにあるWindows手順で`start.ps1`を実行します。
3. 動画リンクまたはローカル動画を読み込み、区間を指定して解析・生成します。
4. 比較画面で結果を確認・修正し、編集可能な`.blend`などを出力します。

## 変更履歴

- 2026-12-27: 初回登録
