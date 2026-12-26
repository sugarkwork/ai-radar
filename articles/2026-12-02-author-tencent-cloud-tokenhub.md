---
name: "Tencent Cloud TokenHub 新規ユーザー無料トライアルの利用条件"
genre: "article"
url: "https://www.tencentcloud.com/jp/document/product/1300/80423"
published: "2026-12-02"
flags: ["unverified"]
risk_notes: "公式文書は2026-12-02更新、キャンペーン期限は2026-12-31と記載。条件は変更される可能性があり、利用時点の公式ページとコンソール表示を確認すること。投稿にある「言語モデルの100万Token枠は主アカウントで共有」は、公式文書の共有対象の記述と整合するが、モデル別の上限配分は文書に明記されていない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KowalPrato4o/status/2136552261618905403"]
fetched_at: "2026-12-26T00:46:00.074013+00:00"
---

# Tencent Cloud TokenHub 新規ユーザー無料トライアルの利用条件

## テーマ

- Tencent Cloud TokenHubの新規ユーザー向け無料トライアル枠と利用条件。

## 著者の主張

- Tencent Cloud公式文書は、キャンペーンを2026年12月31日までとし、各root accountにモデルごと1回の無料トライアルを提供すると説明している。全言語モデルに100万Token、Hy3Dシリーズ各モデルに100 creditsを提供し、いずれも有効期間は1年。モデルの無料枠を取得する際、Hunyuan言語モデルはUSD 30、その他の言語モデルはUSD 10がアカウント残高から一時凍結される。枠は取得日から有効となり、後払いを有効化していない状態で無料枠を使い切るとサービスは自動停止する。

## 裏取り・注意点

- 公式文書で確認できた手順は、TokenHubコンソールを有効化し、Model Galleryからモデルを選択して申請する方法と、対応モデルの初回呼び出し時に自動取得する方法。凍結額はリソース終了後に返金され、返金にはOnline Inference上の対象モデルの全endpoint削除が必要と記載されている。endpoint削除後は関連モデルサービスが利用できなくなる。無料枠はroot account単位で共有、アカウント・モデルごとに1回のみとも記載。これは公式資料の説明であり、独立した実利用確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Tencent Cloud公式「New User Free Trial Package」。最終更新表示: 2026-12-02 14:32:19。https://www.tencentcloud.com/jp/document/product/1300/80423

## 変更履歴

- 2026-12-26: 初回登録
