---
name: "Trimtab"
genre: "finance-quant"
url: "https://github.com/dino1x/Trimtab"
repo: "dino1x/Trimtab"
license: "MIT"
stars: 0
language: "Rust"
created: "2026-11-14"
updated: "2026-11-14"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 20
size_kb: 4289
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿の19/19攻撃拒否はREADMEと一致するが、投稿の93テストに対しREADMEはworkspaceで96テストと記載。差の理由は不明。 作者による報告。バックテストは仮想約定であり、実運用実績ではない。メインネット取引・実資金入金・監査は未実施。テストネットでは現物約定とパーペチュアル取引所を模擬し、自動keeperによる取引送信と片側縮小に対応する現物売却は未実装または未稼働。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dino_imx/status/2121625695814099181"]
fetched_at: "2026-12-21T09:09:54.255242+00:00"
---

# Trimtab

## 出来ること

- READMEによると、USDC vaultでNEAR Intents経由の現物ETHと同額のショートを組み合わせ、資金調達率の受払いを利用する設計。NEAR契約がヘッジ許容範囲やドローダウン等を制限する。MCPサーバー、日次収益表示、検証CLIも含む。

## 目的・背景

- 現物とショートの価格変動を相殺し、資金調達率を収益源とする試み。作者の12か月バックテストでは手数料等控除後の収益は10,000ドル当たり367.17ドル、米国短期国債は385.41ドル。両脚の同時約定を仮定しており、実際には決済時間や取引単位によるずれが生じる。

## 依存関係

- RustのCargo、rustup、cargo-leptos、cargo-nextest、cargo-near、wasm32-unknown-unknownターゲット。テストネット照会には公開RPCを利用する。

## 実行条件

- ローカルデモは鍵、.env、ウォレット不要。Web画面は模擬vaultを表示する。テストネット検証はネットワーク接続が必要で鍵は不要。実資金運用や本番環境の利用条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `cargo install cargo-leptos cargo-nextest cargo-near && rustup target add wasm32-unknown-unknown`
2. `cargo leptos watch` を実行する。
3. デモ画面のDepositで `alice.near` と `250` を入力し、Deposit to demo vaultを押す。
4. 任意で `cargo run -p keeper -- verify` により作者が記録したテストネット取引を照会する。バックテストは `cargo run -p keeper -- backtest`、テストは `cargo nextest run --workspace`。

## 変更履歴

- 2026-12-22: 初回登録
