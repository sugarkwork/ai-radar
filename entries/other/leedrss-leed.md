---
name: "Leed"
genre: "other"
url: "https://github.com/LeedRSS/Leed"
repo: "LeedRSS/Leed"
license: "unknown"
stars: 239
language: "PHP"
created: "2013-03-15"
updated: "2026-12-11"
forks: 40
open_issues: 33
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 21
size_kb: 3114
archived: false
flags: ["unverified"]
risk_notes: "添付READMEはCVE-2026-160697や修正版1.16.1に触れておらず、この脆弱性情報や現行版での状態はREADMEから確認できません。READMEにはApache推奨、PHP対応版、MySQLが前提とありますが、Nginx等は未テストとの記載です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137477530810540515"]
fetched_at: "2026-12-28T16:29:46.871257+00:00"
---

# Leed

## 出来ること

- 自己ホストしてRSS/Atomフィードを購読する軽量リーダー。OPMLのインポート・エクスポートに対応するとREADMEに記載されています。フィード処理はcronでバックグラウンド実行できます。これらはREADMEの説明であり、独立した動作確認はしていません。

## 目的・背景

- フィード取得・処理の待ち時間を利用者に感じさせず、接続時に更新内容を表示することを目的とする、とREADMEで説明されています。

## 依存関係

- README記載の前提は、対応中のPHPバージョンとMySQLです。Apacheが推奨され、Nginx等の他のWebサーバーでは未テストとされています。

## 実行条件

- Webサーバー上に配置し、ブラウザーからinstall.phpを開いてセットアップします。セットアップ後はinstall.phpを削除するようREADMEが案内しています。フィードの自動更新は任意で、cronからphp action.phpを定期実行する方法などが示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、GitHubのリリースアーカイブを取得し、Webディレクトリへ配置、ブラウザーでinstall.phpを開いてセットアップ、完了後にinstall.phpを削除する流れです。自動更新が必要ならcronを設定します。

## 変更履歴

- 2026-12-28: 初回登録
