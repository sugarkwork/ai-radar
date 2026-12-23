---
name: "Cloudflare Containers：デフォルトの単一インスタンス上限を倍増"
genre: "article"
url: "https://developers.cloudflare.com/changelog/post/2026-12-17-double-default-instance-limits/"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "料金や無料枠の扱いはこの更新記事に記載がなく、アカウントのプランごとの条件は確認できていない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135337513124589947"]
fetched_at: "2026-12-23T01:38:05.973342+00:00"
---

# Cloudflare Containers：デフォルトの単一インスタンス上限を倍増

## テーマ

- Cloudflare Containersのデフォルト単一インスタンス資源上限の変更。

## 著者の主張

- Cloudflare公式更新記事によると、全アカウントのデフォルト上限が、インスタンスあたりvCPU 4から8、メモリ12 GiBから24 GiB、ディスク20 GBから40 GBに引き上げられた。上限引き上げ申請なしで、この範囲までのカスタムインスタンスタイプを設定できるとしている。また、最大コンテナイメージサイズはインスタンスディスク容量と一致するため、ディスク上限の拡大により、より大きなイメージも利用できると説明している。これは公式記事の記述であり、独立した実機検証の結果ではない。

## 裏取り・注意点

- 上限値とカスタムインスタンスタイプの設定可否、イメージサイズとの関係は公式更新記事で確認。具体的な設定手順、料金、無料枠、プランごとの利用条件は同記事には記載されていない。実用上の効果や特定ワークロードへの適性は検証されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Cloudflare Developers Changelog「Default single-instance Container limits doubled to 8 vCPU, 24 GiB memory, and 40 GB disk」（2026-12-17）。

## 変更履歴

- 2026-12-23: 初回登録
