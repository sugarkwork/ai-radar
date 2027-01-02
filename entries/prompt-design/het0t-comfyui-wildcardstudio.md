---
name: "Wildcard Studio for ComfyUI"
genre: "prompt-design"
url: "https://github.com/HET0T/ComfyUI-WildcardStudio"
repo: "HET0T/ComfyUI-WildcardStudio"
license: "MIT"
stars: 0
language: "JavaScript"
created: "2026-12-30"
updated: "2027-01-01"
forks: 1
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 707
archived: false
flags: ["unverified"]
risk_notes: "共有ホストでは、ノードのエンドポイントにアクセスできる人がComfyUIから読めるTXT/YAMLファイルを閲覧・プレビューできるとREADMEに記載されています。共有環境での利用時は、ComfyUIの実行アカウントのファイルアクセス範囲に注意してください。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/CY160909/status/2139025803446755759"]
fetched_at: "2027-01-02T03:21:32.451271+00:00"
---

# Wildcard Studio for ComfyUI

## 出来ること

- ComfyUI向けのカスタムノードです。プロンプト内にランダムグループを作り、各グループからseedに応じてフレーズまたはワイルドカードを選びます。選択結果の確認、seedの再抽選、展開後プロンプトのプレビュー、コピー、STRING入力への接続ができます。TXTおよびYAML/YMLのワイルドカードファイルを利用できます。

## 目的・背景

- プロンプトの一部を複数候補から選ぶ形で編集し、周囲のテキストを保ったまま組み合わせを試す用途です。READMEによると、グループごとに選択肢を定義でき、同じseedと選択肢なら周囲のテキストを編集してもグループの選択は変わりません。

## 依存関係

- READMEはPython 3.10以降と、DOM widget supportのあるComfyUIフロントエンドを必要条件として記載しています。YAML対応にはPyYAMLを使用し、ComfyUIに含まれると説明されています。

## 実行条件

- READMEではComfyUI 0.45.0、フロントエンド1.59.1でテストしたと記載されています。ComfyUIを再起動した後、`text/wildcards`内でノードを探して使用します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI Managerで「Wildcard Studio」を検索してインストールするか、`ComfyUI/custom_nodes`で公式リポジトリをcloneし、ComfyUIを再起動します。ノードのプロンプト上で選択箇所にカーソルを置いて「New random group」を作成し、候補フレーズやワイルドカードを追加して保存します。seedを再抽選すると組み合わせをプレビューできます。ワイルドカードファイルを使う場合はフォルダーを選択し、TXTは1行につき1候補、YAML/YMLはネストしたキーから名前を構成します。

## 変更履歴

- 2027-01-02: 初回登録
