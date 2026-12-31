---
name: "Modal"
genre: "link-service"
url: "https://modal.com/"
pricing: "freemium"
pricing_detail: "Starterは月額基本料$0、月$30のコンピュートクレジット付き。超過分は従量課金。GPU料金は秒単位で、CPU・メモリ等も別途課金。Model APIsはクレジット対象外。"
signup_required: true
flags: ["unverified"]
risk_notes: "Starterの月次$30クレジットとGPU単価は確認時点の公式掲載内容。投稿にある「カード」の要件は公式資料で確認できず、GPU利用にはpayment methodが必要と確認。GPU稼働時間の概算はGPU料金のみで、CPU・メモリ等の費用を含まない。"
type: "link"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/jackluos3lpo/status/2138255701566750890"]
fetched_at: "2026-12-31T00:00:00+09:00"
---

# Modal

## 目的

- ローカルPCからModalのクラウド環境へ処理を送り、GPUを使うためのサービス。AI推論・学習などのコンピュート用途に利用できる。

## 何ができるか

- Python SDKやCLIからGPUを指定してクラウドコンテナを実行できる。公式GPUガイドは`gpu="B200+"`でB200またはB300を割り当てる設定を説明し、どちらが割り当てられてもB200料金と記載。B300にはCUDA 13.1以上が必要で、両GPUに互換なコードが条件。公式CLI資料には`modal shell`と`--gpu`、`-c/--cmd`によるコマンド実行が記載されている。投稿の`modal shell --gpu B300 -c "nvidia-smi"`は公式CLIの引数仕様に沿う。実際の割当や再現性は独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- 公式料金ページではStarterが月額$0、月$30のコンピュートクレジット付き。GPUは秒単位課金で、CPUとメモリも課金対象。Starter利用は従量課金で、無料枠を超えた利用等は請求対象となる。料金・GPU単価は確認日時点の掲載情報。

## 登録の要否

- アカウント作成が必要。公式GPUガイドはGPU利用にWorkspaceの支払い方法が必要としている。支払い方法がカードに限定されるかは確認できていない。

## 変更履歴

- 2026-12-31: 初回登録
