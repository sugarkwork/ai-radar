---
name: "灵录 Capwise"
genre: "other"
url: "https://github.com/joeseesun/capwise"
repo: "joeseesun/capwise"
license: "unknown"
stars: 276
language: "Rust"
created: "2026-11-05"
updated: "2026-12-25"
forks: 59
open_issues: 25
commits_30d: 67
commit_cadence: "daily"
commits_90d: 100
size_kb: 597084
archived: false
flags: ["unverified"]
risk_notes: "投稿ではIntel Mac・Windows・Linuxをプレビュー版としていますが、READMEのダウンロード表ではWindows x64とLinux x64（Debian/Ubuntu）が0.3.27プレビュー版、Intel Macが0.3.26プレビュー版です。READMEは投稿記載のモデルサービスの料金条件を特定していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Talonrav7m/status/2136393353994375369"]
fetched_at: "2026-12-25T12:29:13.225654+00:00"
---

# 灵录 Capwise

## 出来ること

- 画面・ウィンドウ・範囲の録画や既存動画の取り込み、字幕の編集・翻訳、文字に基づく音声と映像のカット、拡大表示、タイムライン編集、MP4・GIF・SRT・VTTへの出力に対応するとREADMEに記載されています。字幕認識や翻訳などのAI機能はモデル設定が必要です。CLIではプロジェクト検証、字幕書き出し、複数プロジェクトの動画書き出し手順が案内されています。

## 目的・背景

- チュートリアルなどの画面録画後に、字幕の確認や編集、操作箇所の拡大、動画出力まで同じ作業環境で行うためのデスクトップアプリです。READMEでは基本的な録画・編集・出力は無料で、登録不要と説明されています。

## 依存関係

- ソースからのmacOSビルドにはmacOS、Xcode Command Line Tools、Rust、Bun、およびプロジェクトのネイティブメディア依存関係が必要とREADMEに記載されています。AI機能は字幕認識・内容生成・カバー生成ごとにモデル設定を行います。ローカルモデルの利用にはモデルファイルのダウンロードが必要な場合があります。

## 実行条件

- READMEのダウンロード表では、Apple Silicon MacはmacOS 13.3以降の最新正式版、Windows x64とLinux x64（Debian/Ubuntu）は0.3.27プレビュー版、Intel Macは0.3.26プレビュー版です。プレビュー版はプラットフォームごとに機能と安定性が異なり、Windowsインストーラーは未署名の場合があると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのダウンロード表からOSとプロセッサに合う版を選びます。
2. 必要に応じて画面録画、マイク、カメラを許可します。
3. 画面全体・ウィンドウ・範囲を選んで録画するか、既存動画を読み込みます。
4. 録画後に字幕と自動拡大を確認し、必要なら文字ベースの編集を行って動画または字幕を書き出します。

AI字幕機能を使う場合は「設定 → AIモデル」で音声認識などのモデルを設定します。READMEによると、通常の字幕削除は字幕文字だけを変更し、対応する音声・映像を切るには「按文字剪辑视频」で範囲を確認して適用します。

## 変更履歴

- 2026-12-25: 初回登録
