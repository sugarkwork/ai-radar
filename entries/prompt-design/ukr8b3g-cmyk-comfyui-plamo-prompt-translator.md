---
name: "ComfyUI-PLaMo-Prompt-Translator"
genre: "prompt-design"
url: "https://github.com/ukr8b3g-cmyk/ComfyUI-PLaMo-Prompt-Translator"
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはGitHub API上でunknown。READMEに対応言語の一覧や日本語の翻訳対応範囲は明記されていないため不明。記載された手順・機能はREADMEに基づくもので、独立した実機検証は未実施。 GitHub APIでライセンスを確認できていません。"
repo: "ukr8b3g-cmyk/ComfyUI-PLaMo-Prompt-Translator"
stars: 3
forks: 1
open_issues: 0
size_kb: 559
language: "Python"
created: "2026-11-15"
updated: "2026-11-20"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 11
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/aiaicreate/status/2123207313314189396"]
fetched_at: "2026-12-24T09:53:25.376478+00:00"
---

# ComfyUI-PLaMo-Prompt-Translator

## 出来ること

- PLaMo 3 Translate 0.8Bでプロンプトと通常のテキストを翻訳するComfyUIカスタムノード。原文と翻訳を並べて編集し、結果をSTRINGとして別ノードに渡せる。READMEにはLocal版とLM Studio版の2種類が記載されている。

## 目的・背景

- ComfyUI内で翻訳し、確認・編集したテキストを後続ノードへ接続する用途。READMEは翻訳処理の構成として、ComfyUI内でPyTorchを使うLocal版とLM Studioのローカルモデルサーバーを使う版を案内している。

## 依存関係

- Local版はComfyUIのPython環境、PyTorch、Transformers 4.56.0以上、Accelerate、Numbaが必要とREADMEに記載。PyTorchのビルドはComfyUI環境とハードウェアに合わせる。LM Studio版はLM Studioのローカルモデルサーバーを使用する。

## 実行条件

- READMEのv1.2.1手順ではWindows、Linux、macOS向けの導入例がある。Local版のBF16 Transformersモデルは約1.78 GB、LM Studio版の推奨Q4_K_M GGUFは約573 MB。Local版は初回翻訳時にモデルを取得でき、保存済みモデルを使う後続翻訳はオフラインで行えるとREADMEに説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHubのv1.2.1 Source code ZIPをComfyUIのcustom_nodes内へ展開し、フォルダー名をComfyUI-PLaMo-Prompt-Translatorにする。またはREADME記載のgit cloneコマンドでv1.2.1を取得する。2. ComfyUIを再起動し、PLaMo / Textからノードを追加する。3. Local版では歯車メニューで依存パッケージを確認し、必要なら表示されるインストールコマンドをComfyUIで使うPython環境に対して実行する。4. Sourceにテキストを入力して翻訳先を選び、Translateを押す。READMEによると既定モデルがなければ初回に取得される。

## 変更履歴

- 2026-12-24: 初回登録
