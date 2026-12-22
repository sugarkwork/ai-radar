---
name: "Homescape"
genre: "other"
url: "https://github.com/muratozturkdev/homescape"
repo: "muratozturkdev/homescape"
license: "GPL-3.0"
stars: 314
language: "TypeScript"
created: "2026-11-07"
updated: "2026-12-21"
forks: 50
open_issues: 2
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 92
size_kb: 66610
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122245790991335831"]
fetched_at: "2026-12-21T18:36:52.121154+00:00"
---

# Homescape

## 出来ること

- Home Assistantのエリアとエンティティを基に、ブラウザー内に家の3D表示を作成し、3D空間で部屋や壁などを編集して家具・機器を配置し、エンティティに紐付けられます。照明、空調、カバー、メディアプレーヤーなどの状態表示や操作に対応するとREADMEは説明しています。Home Assistant経由でローカルに動作し、インストール後は家庭内ネットワークでインターネットなしでも使えるとREADMEに記載されています。これらはREADMEの機能説明であり、独立した実機検証ではありません。

## 目的・背景

- Home Assistantの住宅内の機器や状態を、操作可能な3Dドールハウスとしてブラウザーで確認・編集するプロジェクトです。

## 依存関係

- Home Assistantアドオンとして導入する方法、HACS経由またはビルド済みファイルを配置する方法、Node.jsを使う開発・単独実行方法がREADMEに記載されています。

## 実行条件

- Home Assistantでの利用にはChrome 111、Safari 16.4、Firefox 128以降のブラウザーが必要とREADMEにあります。Android版Home AssistantアプリではAndroid System WebViewを使います。開発・単独実行にはNode.js 22.13以降が必要です。

対応言語: README記載の対応UI言語は英語、ドイツ語、スペイン語、フランス語、イタリア語、オランダ語、ポーランド語、ポルトガル語、ロシア語、トルコ語、ヒンディー語、日本語、韓国語、中国語。デバイスまたはHome Assistantの言語を自動使用すると説明されている。（出典: https://github.com/muratozturkdev/homescape）
日本語対応: README記載のUI対応言語に日本語を含み、デバイスまたはHome Assistantの言語を自動使用します。（出典: https://github.com/muratozturkdev/homescape）

## 最短手順

- Home AssistantのSettings > Apps > Install appから右上メニューのRepositoriesを開き、`https://github.com/muratozturkdev/homescape`を追加します。Homescapeをインストールして起動し、サイドバーから開きます。Appsが使えないContainer/Core環境では、READMEが案内するHACSのIntegration型カスタムリポジトリ、または`/config/www/homescape`へのビルド済みファイル配置とWebpageダッシュボードの方法を利用できます。

## 変更履歴

- 2026-12-22: 初回登録
