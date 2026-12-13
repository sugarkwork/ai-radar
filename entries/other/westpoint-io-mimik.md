---
name: "Mimik"
genre: "other"
url: "https://github.com/westpoint-io/mimik"
repo: "westpoint-io/mimik"
license: "MIT"
language: "TypeScript"
created: "2026-03-20"
updated: "2026-12-11"
forks: 250
open_issues: 5
commit_cadence: "daily"
size_kb: 29365
archived: false
flags: ["unverified"]
risk_notes: "Smart blurはトップフレームのテキストノードと入力値を対象とし、iframe、Shadow DOM、画像内文字などは対象外。記録前のスクリーンショットには遡及適用されない。README記載のプライバシー・機能説明は作者の説明であり、独立検証していない。"
stars: 2114
commits_30d: 41
commits_90d: 100
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/ruyi3699/status/2121458854244540425"]
fetched_at: "2026-12-13T16:33:12.320303+00:00"
---

# Mimik

## 出来ること

- ブラウザー拡張機能はタブ、デスクトップアプリは画面上のアプリを記録し、クリック、入力、ショートカット、クリップボード操作、ドラッグ、ページ遷移などをステップ化。各ステップに対象を強調・拡大したスクリーンショットを付け、ガイドを編集、再生、書き出しできる。拡張機能限定のSmart blurはメールアドレス、電話番号、SSN、カード番号、IP/MACアドレス等をマスクする機能としてREADMEに記載されている。

## 目的・背景

- 反復作業の手順書、製品チュートリアル、チームメンバーのオンボーディング向けに、操作を記録して共有可能なガイドを作成する。

## 依存関係

- 任意のAI説明文生成にはOpenAIまたはAnthropicのAPIキーが必要。音声ナレーションの文字起こしにはOpenAIまたはGroqのキーが必要。

## 実行条件

- Chrome、Firefox、Edgeのブラウザー拡張機能を提供。デスクトップ版はWindowsとLinux向け。Linuxパッケージはx86_64で、録画にはX11セッションが必要。Ubuntu 24.04以降ではdebを使うようREADMEが案内しており、AppImageは起動時に終了すると記載。macOS版は未提供（Coming soon）。Smart blurとGuide Meには拡張機能上のライブWebページが必要。

対応言語: アプリはドイツ語、英語、スペイン語、フランス語、日本語、韓国語、ブラジルポルトガル語、ロシア語、簡体字中国語、繁体字中国語に対応。AI説明文の生成言語は別設定で、README記載は英語、スペイン語、ポルトガル語、フランス語、ドイツ語、中国語。（出典: https://github.com/westpoint-io/mimik）
日本語対応: アプリの表示言語に日本語を含む。AI説明文の生成言語として日本語はREADME記載のリストに含まれず、対応は確認できない。（出典: https://github.com/westpoint-io/mimik）

## 最短手順

- READMEのGetting Startedに従い、対応ブラウザーに拡張機能を導入するか、対応OS向けデスクトップ版を入手する。録画を開始し、記録したい操作を行うと、操作ごとにスクリーンショット付きのステップガイドが生成される。必要に応じて編集、再生、書き出しを行う。

## 変更履歴

- 2026-12-13: 初回登録
