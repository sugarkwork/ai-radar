---
name: "ComfyUI Music Style Selector"
genre: "prompt-design"
url: "https://github.com/VRAM-Hoarder/ComfyUI_Music_Style_Selector"
repo: "VRAM-Hoarder/ComfyUI_Music_Style_Selector"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-20"
updated: "2026-12-25"
forks: 1
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 66
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2136671644014027234"]
fetched_at: "2026-12-26T10:16:57.640223+00:00"
---

# ComfyUI Music Style Selector

## 出来ること

- READMEによると、14カテゴリ・224種類の音楽スタイルを通常のドロップダウンから選べます。選択内容から、指定した接頭辞、スタイル名、BPMの目安、キー傾向、主要楽器を含むテキスト行とスタイル名を出力します。`Auto (let the model decide)` は空文字を出力します。スタイルの傾向値はREADMEで「rough, typical tendencies」とされ、厳密な規則ではありません。

## 目的・背景

- スタイル候補を長い一覧から選び、音楽生成用プロンプトやLLMのプロンプト拡張へ渡すためのComfyUIカスタムノードです。READMEは、通常のドロップダウンを使うことで選択肢ごとにフィールドを並べる方式よりノードが大きくならない点を説明しています。

## 依存関係

- READMEには追加のPythonパッケージは不要とあります。フロントエンド拡張を読み込む`WEB_DIRECTORY`対応のComfyUIフロントエンドが必要です。

## 実行条件

- READMEでは、現行の`WEB_DIRECTORY`対応フロントエンドを備えたComfyUIが要件とされています。Nodes 2.0（Vue nodes、ベータ）では出力ソケットの表示とリンク位置に問題があり、クラシックレンダラーでテストしたとの記述があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをComfyUIの`custom_nodes`へcloneするか、GitHubのZIPを同フォルダーへ展開し、ComfyUIを再起動してブラウザーを再読み込みします。ノードは`utils/text`カテゴリまたはノード検索から選択できます。`genre_line`を文字列連結ノードでプロンプトへ追加する例がREADMEにあります。スタイル一覧を編集した場合もComfyUIを再起動します。

## 変更履歴

- 2026-12-26: 初回登録
