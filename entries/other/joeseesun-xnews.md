---
name: "X News"
genre: "other"
url: "https://github.com/joeseesun/xnews"
repo: "joeseesun/xnews"
license: "unknown"
stars: 149
language: "HTML"
created: "2026-11-05"
updated: "2026-12-27"
forks: 18
open_issues: 0
commits_30d: 60
commit_cadence: "daily"
commits_90d: 100
size_kb: 40675
archived: false
flags: ["unverified"]
risk_notes: "READMEは「完全で自然な中国語への書き換え」と説明しているが、品質や実用性は独立検証していない。GitHub APIのライセンス欄はunknownだが、READMEにはMITと記載されているため、リポジトリのライセンス表示は要確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/shenxiankk/status/2125044480571314433"]
fetched_at: "2026-12-27T20:17:47.589667+00:00"
---

# X News

## 出来ること

- READMEによると、海外の創業者による長文投稿、X Articles、話題のAI動画を中国語に書き換え、元記事へのリンクと原メディアを添えて公開するサイト。公開サイトとRSSのURLもREADMEに記載されている。書き換え品質の独立検証はしていない。

## 目的・背景

- READMEは、英語の創業者投稿・X Articles・AI動画を選んで中国語の記事として公開する日次運用を説明している。特定アカウントや研究者、企業を追跡する設定方法は、提示されたREADMEの範囲では確認できない。

## 依存関係

- READMEの開発手順ではPython仮想環境、requirements.txt、npm依存関係を使う。利用するパッケージの詳細は提示されたREADMEに記載されていない。日次更新では既存のXツールとWebFetchを使うと記載されている。

## 実行条件

- 開発手順はPython仮想環境を作成してrequirements.txtをインストールし、npm install、npm test、npm run previewを実行する構成。公開運用はNginxの静的ファイルを主系統とし、Workerをフォールバックとして記載。OSや各ツールのバージョン要件は提示されたREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 英語の創業者投稿、X Articles、話題のAI動画を選ぶ。2. 既存のXツールとWebFetchで取得する。3. READMEが案内する編集プロンプト類に従い、テキストと画像・動画・音声を含む各添付を処理してcontent/articles/<id>.jsonを作る。4. npm testを実行し、テスト済みのソースと生成済みpublic/をコミットしてpushする。5. 公開権限がある場合はnpm run deployで公開し、README記載の手順で確認する。

## 変更履歴

- 2026-12-27: 初回登録
