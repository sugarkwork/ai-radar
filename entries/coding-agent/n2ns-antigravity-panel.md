---
name: "Antigravity Panel"
genre: "coding-agent"
url: "https://github.com/n2ns/antigravity-panel"
repo: "n2ns/antigravity-panel"
license: "Apache-2.0"
stars: 983
language: "TypeScript"
created: "2025-12-09"
updated: "2026-12-09"
forks: 49
open_issues: 3
commits_30d: 20
commit_cadence: "daily"
commits_90d: 87
size_kb: 4056
archived: false
flags: ["unverified"]
risk_notes: "クォータ監視はローカルAntigravity環境が公開する内部メトリクスに依存する実験的機能で、READMEでも現状有姿での提供とされている。投稿が述べる「使い方の傾向」の表示は、提示されたREADME本文では確認できなかった。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/tetumemo/status/2121892049985425851"]
fetched_at: "2026-12-18T09:17:40.292769+00:00"
---

# Antigravity Panel

## 出来ること

- 公式READMEによると、サイドバーでモデル別クォータ残量とリセット時期、クォータ使用傾向、会話コンテキスト使用量を確認できる。残量が少ない場合のステータス表示や、キャッシュの閲覧・削除機能もある。

## 目的・背景

- Antigravity IDEのローカルLanguage Serverからクォータ情報を読み取り、IDE内で使用状況を確認する拡張として紹介されている。クォータ監視は内部メトリクスに依存する実験的機能とREADMEに記載されている。

## 依存関係

- Antigravity IDEのローカルLanguage Serverを使用する。VS Codeでは、統合ターミナルからagy CLIを起動し、そのローカルサーバーを利用する。

## 実行条件

- Windows、macOS、Linuxに対応するとREADMEに記載。利用開始時はAntigravity IDEを起動してサインインする。VS Codeで使う場合はagy CLIの起動が必要。

対応言語: UI対応言語として英語、簡体字中国語、繁体字中国語、日本語、フランス語、ドイツ語、スペイン語、ブラジルポルトガル語、インドネシア語、イタリア語、韓国語、ロシア語、ポーランド語、トルコ語、ベトナム語を列挙。（出典: https://github.com/n2ns/antigravity-panel）
日本語対応: UIラベルと技術用語を除くUIロケールとして日本語に対応。READMEはUIラベルと技術用語は全ロケールで英語のままと説明。（出典: https://github.com/n2ns/antigravity-panel）

## 最短手順

- Antigravity IDEの拡張機能画面で「Antigravity Panel」を検索してインストールする。IDEにサインインした状態でアクティビティバーのAntigravity Panelアイコンを開く。GitHub ReleasesのVSIXを使う場合は、拡張機能画面の「Install from VSIX...」から選択する。

## 変更履歴

- 2026-12-18: 初回登録
