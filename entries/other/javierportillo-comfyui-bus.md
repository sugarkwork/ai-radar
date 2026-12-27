---
name: "ComfyUI Bus"
genre: "other"
url: "https://github.com/javierportillo/comfyui-bus"
flags: ["unverified"]
risk_notes: "作者のREADMEに記載された機能・制限を掲載。独立した動作確認はしていない。Vue nodes modeではテストされていない。"
repo: "javierportillo/comfyui-bus"
stars: 9
forks: 1
open_issues: 0
size_kb: 237
language: "JavaScript"
created: "2026-11-21"
updated: "2026-12-04"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/wildmindai/status/2124473971944919177"]
fetched_at: "2026-12-27T01:43:44.568154+00:00"
---

# ComfyUI Bus

## 出来ること

- Busノードに出力を接続してメンバーを作成し、Busのidを設定すると、別のBusからsourceとして参照できる。参照先では継承した値を下流向けに上書きでき、メンバーの追加、名前変更、並べ替えもできる。READMEは、プロンプトをバックエンドへ送る際に通常のリンクへ解決するフロントエンド専用ノードと説明している。

## 目的・背景

- 作者は、大きなワークフローでコンテキスト／バスノードを使う際の、配線の見通し、切断時のスロット消失、順序変化の問題に対処する目的を説明している。

## 依存関係

- READMEによるとPython依存関係はない。

## 実行条件

- ComfyUI frontend 1.58.5以上が必要。クラシックキャンバス向けで、Vue nodes modeではテストされていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI-Managerで「Bus」を検索するか、Comfy CLIで `comfy node install comfyui-bus` を実行する。手動の場合はComfyUI/custom_nodesで作者のGitHubリポジトリをcloneし、ComfyUIを再起動する。Busを追加してidを `load` に設定し、出力を `+` スロットへ接続してメンバーを作成する。別のBusのsourceを `load` に設定するとメンバーを参照できる。

## 変更履歴

- 2026-12-27: 初回登録
