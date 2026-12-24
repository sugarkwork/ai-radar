---
name: "MARP Slides"
genre: "coding-agent"
url: "https://github.com/robonuggets/marp-slides"
repo: "robonuggets/marp-slides"
license: "unknown"
stars: 336
language: "unknown"
created: "2026-04-08"
updated: "2026-04-08"
forks: 58
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 76
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はMuse・Claude・Codexに対応すると述べるが、READMEが説明するのはClaude Code向けスキルであり、MuseとCodexへの対応は記載されていない。 元投稿はMuse・Claude・Codexで利用できると述べているが、READMEが明記する対象はClaude Code。ほかの環境での対応はREADMEから確認できない。README記載の手順・機能は独立実測していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/HadiATG666/status/2133835758100418972"]
fetched_at: "2026-12-24T17:26:44.309904+00:00"
---

# MARP Slides

## 出来ること

- READMEによると、Claude Code向けのスキルで、MARPプレゼンの作成を支援する。SVGチャート、メトリックカード、ゲージ、スパークライン、進捗バー、テーマ、レイアウト要素などの例を含む。PDF、PowerPoint、HTMLへの出力コマンドも掲載されている。

## 目的・背景

- READMEは、22個の作例を参照させることで、部品の使い方だけでなくスライドの構成や見た目の組み立て方も学ばせる目的を説明している。これはREADMEの説明であり、品質向上の独立検証ではない。

## 依存関係

- README記載の手順ではClaude CodeとMarp for VS Codeを使う。エクスポート例は`npx @marp-team/marp-cli`を使用する。

## 実行条件

- READMEには、スキルのフォルダをClaude Codeへ`claude --add-dir ./marp-slides`で追加する方法、またはプロジェクトの`.claude/skills/`へ配置する方法が記載されている。Marp for VS Codeでは`markdown.marp.enableHtml`と`markdown.marp.allowLocalFiles`を有効にする設定例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、リポジトリを取得し、Claude Codeへスキルフォルダを追加する。Marp for VS CodeをインストールしてHTMLとローカルファイルの設定を有効にし、作りたい内容をClaude Codeに依頼する。出力はREADME掲載のMarp CLIコマンドでPDF、PPTX、HTMLにできる。

## 変更履歴

- 2026-12-24: 初回登録
