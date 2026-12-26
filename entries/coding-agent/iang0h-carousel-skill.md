---
name: "Carousel skill"
genre: "coding-agent"
url: "https://github.com/iang0h/carousel-skill"
repo: "iang0h/carousel-skill"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-12"
updated: "2026-12-13"
forks: 0
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 7193
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/jaxxchen003/status/2132616121912017303"]
fetched_at: "2026-12-26T13:41:07.128460+00:00"
---

# Carousel skill

## 出来ること

- READMEによると、トピックとブランドカラーを指定し、編集可能な単一HTML内にカルーセルを配置する。6枚投稿または参照カードセットを作成でき、検査スクリプトはコントラスト、余白、重なり、語数を確認する。エクスポーターはスライドをPNGに出力する。

## 目的・背景

- READMEでは、エージェントが読み込むSKILL.md、デザインシステムとコンテンツモデルの参照資料、HTMLテンプレート、検査スクリプト、ヘッドレス出力スクリプトを組み合わせた構成として説明されている。テンプレートのSVGイラストを使えば画像APIなしで投稿を作れるとしている。

## 依存関係

- README記載では、検査・出力スクリプトの実行にChromeまたはChromiumが必要。pipパッケージやnode modulesは不要とされている。

## 実行条件

- CLIエージェントではリポジトリをcloneしてSKILL.mdを参照させる。通常のチャットアプリではSKILL.mdとreference/design-system.mdを貼り付け、生成HTMLをChromeで開いて出力する手順がREADMEに記載されている。ローカル検査・出力コマンドは `python3 scripts/check.py deck.html` と `python3 scripts/export.py deck.html`。この環境での実行・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では `git clone https://github.com/iang0h/carousel-skill ~/carousel-skill` の後、エージェントに `Read ~/carousel-skill/SKILL.md` と依頼する。生成したHTMLは `python3 scripts/check.py deck.html` で検査し、`python3 scripts/export.py deck.html` でPNG出力する。READMEは検査がChrome上でテキスト位置やコントラスト等を測ると説明しているが、実用性・再現性は独立確認していない。

## 変更履歴

- 2026-12-26: 初回登録
