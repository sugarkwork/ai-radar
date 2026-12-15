---
name: "OnlyTranslate（只译）"
genre: "link-service"
url: "https://github.com/airhunter/OnlyTranslate"
repo: "airhunter/OnlyTranslate"
license: "unknown"
stars: 260
language: "TypeScript"
created: "2026-04-01"
updated: "2026-12-13"
forks: 21
open_issues: 8
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 57
size_kb: 160960
archived: false
flags: ["unverified"]
risk_notes: "各翻訳サービスの料金、API利用上限、アカウントや支払い方法の要否はこのREADMEではサービス別に確認できない。利用条件は各サービス提供元で要確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/fhwofjow51260/status/2121585388254842952"]
fetched_at: "2026-12-15T08:47:25.051694+00:00"
---

# OnlyTranslate（只译）

## 出来ること

- Chrome・Edge・Firefox向けのブラウザー拡張。ウェブページの原文と訳文の対照表示、動画の原字幕を使った二言語字幕、ローカルEPUB、ローカルまたはアクセス可能なオンラインPDFの翻訳読書機能をREADMEで案内している。動画字幕翻訳には読み取り可能な原字幕が必要。EPUBはDRMなしのものが対象で、スキャン画像のみのPDFは翻訳できない場合がある。翻訳対象テキストは選択した翻訳サービスへ送信される。これらはREADME記載の機能説明であり、独立した動作検証ではない。

## 目的・背景

- READMEは「翻訳」に機能を絞った二言語読書用ブラウザー拡張と説明している。プロジェクトはFluentReadを基に開発され、動画字幕翻訳やEPUB・PDF読書機能などを追加したとしている。

## 依存関係

- 技術スタックはWXT、Vue 3、TypeScript、Manifest V3。PDFの任意のレイアウト解析機能はPP-DocLayout-MモデルとONNX Runtime Webを利用する。

## 実行条件

- Chrome、Edge、Firefoxに対応。通常のウェブページで利用できるが、ブラウザー内部ページ、拡張機能ストア、安全制限ページ、一部の埋め込みコンテンツでは実行できない場合がある。動画字幕翻訳には動画側の読み取り可能な字幕トラックが必要。EPUBはローカルのDRMなしファイルが対象。PDF翻訳には抽出可能なテキストが必要。

対応言語: 翻訳先として簡体字中国語、繁体字中国語、英語、日本語、韓国語、フランス語、ロシア語、スペイン語、ドイツ語、ポルトガル語、イタリア語、インドネシア語の12言語を記載。UI言語は簡体字中国語、英語、繁体字中国語、日本語。（出典: https://github.com/airhunter/OnlyTranslate）
日本語対応: README記載の翻訳先12言語に日本語を含む。UI言語にも日本語を含む。（出典: https://github.com/airhunter/OnlyTranslate）

## 最短手順

- 公式READMEの手順：Chrome Web Store、Microsoft Edge Add-ons、Firefox Add-onsのいずれかから拡張をインストールし、翻訳したい通常のウェブページを開く。ツールバーの拡張アイコンから翻訳サービスを選ぶ。Microsoft翻訳やGoogle翻訳などは設定なしで開始でき、AIサービスには対応するAPIキーを設定する。初回は「双语对照 + 识文」を選び、「翻译当前页面」を実行する。

## 変更履歴

- 2026-12-15: 初回登録
