---
name: "Introducing Autonomous WAF: The attack is in the pattern"
genre: "article"
url: "https://blog.cloudflare.com/autonomous-waf/"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "初期結果はCloudflare社内ベンチマークおよび少数ゾーン・短期間のベータ観測として記事が報告したもの。記事自身が本番精度を示すには時期尚早としている。投稿文の「1時間で100万回超、約3分の2が真人間に見える」という説明は、確認した公式記事の記載と一致せず、記事では別の事例として約1,000クライアントによるパスワードリセットページへの反復アクセス等を報告している。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/KOF97AI/status/2137803676748308970"]
fetched_at: "2027-01-01T02:27:33.711002+00:00"
---

# Introducing Autonomous WAF: The attack is in the pattern

## テーマ

- Cloudflareが発表したAutonomous WAFについて、単一リクエストのシグネチャ判定を補完する、ゾーンのトラフィックを時間経過に沿って分析する仕組みを解説する記事。

## 著者の主張

- Cloudflareによると、Autonomous WAFはおよそ10分ごとに直近のトラフィックをゾーン固有の基準と比較し、ヒューリスティックで候補を抽出、軽量MLで順位付けし、上位候補を複数のLLM等で確認する。閉鎖ベータでは検出を通知し、ブロック用WAFルールを推奨するが、既定で通信をブロック・チャレンジしない。推奨ルールは過去7日間のログで影響を確認すると説明している。記事が報告するベータ最初の65時間では17ゾーンを分析し、4ゾーンで15件の検出にまとめられる30件のアラートを出した。これらはCloudflareの説明・報告であり、独立検証結果ではない。

## 裏取り・注意点

- 公式記事は、閉鎖ベータの初期結果を少数ゾーン・短期間の観測と位置づけ、ライブ精度を示すには時期尚早としている。記事中の約96%という値は、社内のラベル付き保留ベンチマークで高・重大度アラートのうち実攻撃だった割合としてCloudflareが報告したもので、一般環境での精度保証ではない。投稿本文の「一時間で100万回超、約3分の2が真人間に見える」事例は確認した公式記事では見当たらず、記事の記述として採用しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Cloudflare公式ブログ「Introducing Autonomous WAF: The attack is in the pattern」: https://blog.cloudflare.com/autonomous-waf/

## 変更履歴

- 2027-01-01: 初回登録
