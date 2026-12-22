---
name: "YouTube Digest"
genre: "other"
url: "https://github.com/zarazhangrui/youtube-digest"
repo: "zarazhangrui/youtube-digest"
license: "MIT"
stars: 1899
language: "JavaScript"
created: "2026-03-13"
updated: "2026-08-27"
forks: 277
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 5107
archived: false
flags: ["unverified"]
risk_notes: "Supadataの料金情報はREADME記載時点（2026-08-09）の内容で、変更される可能性があります。現在の料金・利用条件は未確認です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ruyi3699/status/2122262903109665180"]
fetched_at: "2026-12-21T20:21:16.000651+00:00"
---

# YouTube Digest

## 出来ること

- READMEによると、ChromeのサイドパネルでYouTube動画のタイムスタンプ付き字幕を表示し、原文・簡体字中国語訳・対訳表示を切り替えられます。字幕内の語句検索、AIによる概要・章・引用の生成、選択した字幕の説明、タイムスタンプ付きノートの保存にも対応すると説明されています。これらはREADMEに記載された機能で、独立した動作検証結果ではありません。

## 目的・背景

- 長いYouTube動画を字幕や要約を使って読み進め、重要箇所へタイムスタンプから戻れるようにする学習支援用Chrome拡張としてREADMEで紹介されています。

## 依存関係

- READMEでは、字幕取得にSupadata APIキー、概要・説明・翻訳・ノート整形にDeepSeek APIキーが必要とされています。公開版のAIプロバイダーはDeepSeek V4 Flashのみで、Supadataの字幕取得はnativeモードに固定されます。

## 実行条件

- README記載の対応条件はGoogle Chrome 116以降、標準のyoutube.com/watch動画ページ、Supadataから取得できるネイティブ字幕です。未パッケージの拡張としてローカルに配置し、Chromeの拡張機能ページでDeveloper modeを有効にしてLoad unpackedからmanifest.jsonを含むフォルダーを読み込みます。READMEではShorts、ライブ配信、非公開・アクセス制限動画、ネイティブ字幕がない動画は動作しない場合があるとし、Firefox、Safari、モバイルブラウザー、他のChromiumブラウザーは未テストまたは非対応としています。

対応言語: 字幕表示は原文、簡体字中国語訳、原文と中国語の対訳。Supadataが別のネイティブ言語字幕を返す場合はそれを表示することがある。AI機能等の自然言語対応範囲はREADMEから確定できない。（出典: https://github.com/zarazhangrui/youtube-digest）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式GitHubリポジトリからZIPを取得して、継続して使うフォルダーへ展開します。2. Chromeでchrome://extensionsを開き、Developer modeを有効にしてLoad unpackedを選び、manifest.jsonがあるフォルダーを読み込みます。3. SupadataとDeepSeekの各自のアカウントでAPIキーを用意し、拡張のSettingsに入力します。キーはチャットやソースファイルに貼らないようREADMEが案内しています。4. 字幕のある通常のYouTube動画を開き、拡張アイコンからサイドパネルを表示します。字幕・表示言語・Overview・選択範囲の説明・Notesを利用します。

## 変更履歴

- 2026-12-22: 初回登録
