---
name: "PaperDraw"
genre: "agent-framework"
url: "https://github.com/xzx34/PaperDraw"
flags: ["unverified"]
risk_notes: "READMEの作例では初稿4案に合計約870万入力トークン、約20万出力トークンを使用したと著者が報告している。一般的な消費量や費用は不明。論文・データは利用するモデルサービスに送信され得る。"
repo: "xzx34/PaperDraw"
stars: 1165
forks: 65
open_issues: 1
size_kb: 2744
language: "Python"
created: "2026-12-16"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/NFT_Chen/status/2133562396640002340"]
fetched_at: "2026-12-25T02:54:25.753047+00:00"
---

# PaperDraw

## 出来ること

- 論文のFigure 1、説明図、実験図、実験表、付録の図表を作成する。Figure 1は4つの描画担当が独立して設計し、著者が選択する。本文の残りの図表は計画後に各2案を作成する。READMEによれば、校正後にフォント埋め込み済みのベクターPDFを出力し、キャプションと再構築コマンドをLaTeXに組み込む。

## 目的・背景

- 論文と実験データに基づく図表制作を、計画・描画・校正・組み込みの独立した呼び出しに分ける。配色や書体などの指針は編集可能なテキストで管理する。最終的な案の選択と修正指示は人間が行う。

## 依存関係

- Python 3.10以上、ChromeまたはChromium、tectonicまたはlatexmk。Claude CodeとCodex向けのモデル接続が用意されているとREADMEに記載されている。モデルファミリーは1つでも利用でき、著者は多様性のために2つを推奨する。

## 実行条件

- READMEの対応環境はmacOS、Linux、WSL。方法と主要結果がほぼ完成した論文を用意する。初回のモデル呼び出し前に、利用するモデルサービスを確認して原稿とデータの送信を許可する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/xzx34/PaperDraw` で取得する。
2. エージェントに `Read INSTALL.md in PaperDraw and complete the installation.` と指示する。
3. `Use PaperDraw to draw Figure 1 for the paper in /path/to/paper.` と指示する。
4. 4案から選択し、必要な修正を伝える。校正と組み込み後にコンパイルしたページを確認する。

## 変更履歴

- 2026-12-25: 初回登録
