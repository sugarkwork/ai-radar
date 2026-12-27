---
name: "Doory"
genre: "link-service"
url: "https://github.com/shaongitbd/doory"
repo: "shaongitbd/doory"
license: "unknown"
stars: 3286
language: "TypeScript"
created: "2026-10-10"
updated: "2026-12-25"
forks: 329
open_issues: 23
commits_30d: 73
commit_cadence: "daily"
commits_90d: 100
size_kb: 36969
archived: false
flags: ["unverified"]
risk_notes: "READMEでは同梱テンプレートは10点とされている。投稿にある「素材が充実」という印象は、公式READMEの説明と区別して扱う。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2124808929003872678"]
fetched_at: "2026-12-27T10:43:41.273474+00:00"
---

# Doory

## 出来ること

- ブラウザーでポスター、SNS投稿、スライド、招待状、履歴書、サムネイル、名刺などを編集できる。テンプレートまたは白紙から始め、PNG、JPG、SVG、PDF、MP4、WebM、GIFに書き出せる。アイコン約27,500点、背景除去、アニメーション、共有リンク、コメント、バージョン履歴、リアルタイム共同編集もREADMEに記載されている。

## 目的・背景

- READMEは、Dooryをブラウザーで動くデザインエディターと説明している。ゲスト利用ではアカウントなしで開始でき、作業はその端末のブラウザー内に保存される。プロジェクトは初期段階で、同梱テンプレートは10点と記載されている。

## 依存関係

- READMEの記載では、ブラウザー側はReact 19、TypeScript、Vite、Fabric.js、Yjs、Zustand。サーバー側はDjango 5、Django REST Framework、Channels、PostgreSQL。Docker Composeとnginxを使用し、RedisとS3互換ストレージは任意。

## 実行条件

- DockerまたはDockerなしでセルフホストできる。DockerのREADME手順では、.envにDJANGO_SECRET_KEYとPOSTGRES_PASSWORDを設定し、docker compose up -d --buildを実行した後、APIコンテナ内で管理者アカウントを作成する。新規サイトには初期コンテンツがないため、テンプレート、フォント、アイコン、音声などのスターターコンテンツを別途追加する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- セルフホストの場合、公式README記載の手順に従い、.env.exampleを.envへコピーしてDJANGO_SECRET_KEYとPOSTGRES_PASSWORDを設定し、docker compose up -d --buildを実行する。その後、docker compose exec api python manage.py createsuperuserで管理者を作成する。

## 変更履歴

- 2026-12-27: 初回登録
