---
name: "Polymarket AI Trading Bot"
genre: "finance-quant"
url: "https://github.com/leftamber/Polymarket-AI-Trading-Bot"
repo: "leftamber/Polymarket-AI-Trading-Bot"
license: "unknown"
stars: 46
language: "TypeScript"
created: "2026-10-02"
updated: "2026-10-21"
forks: 31
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 34
size_kb: 1870
archived: false
flags: ["unverified"]
risk_notes: "READMEはMITと表示するが、取得済みGitHubメタデータのlicenseはunknown。ライセンス本文は未確認。収益性や実取引での有効性を示す検証条件・実績は取得資料から確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/kanta13jp1/status/2134125427585409165"]
fetched_at: "2026-12-22T14:49:21.170974+00:00"
---

# Polymarket AI Trading Bot

## 出来ること

- READMEによると、YES/NO価格の合計を使った裁定候補の検出、スプレッドを利用するマーケットメイク、BTC 15分市場の複数シグナル統合を備える。ペーパートレード、ランダムウォークによる板のバックテスト、リスク上限、LLMによる設定提案も説明されている。実市場での利益は未確認。

## 目的・背景

- Polymarketの予測市場を監視し、価格差や板情報に基づく戦略を扱うTypeScript製ボット。READMEのバックテストは合成板を用いるため、実市場での約定や収益性を直接証明しない。

## 依存関係

- Node.js 18以上、TypeScript 5。READMEはPolymarketのGamma/CLOB/Data APIと、任意のAIプロバイダーとしてOpenAI、OpenRouter、Anthropic、custom、demoを記載。依存パッケージ一覧は添付範囲では不明。

## 実行条件

- READMEはmacOSとWindowsのインストールガイドを掲載。Windowsリンクの表示名とリンク先パスは一致しない。実取引にはPolygon上のUSDCとウォレット認証情報が必要と説明されている。設定はdata/settings.jsonを使用。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の起動コマンドは `npm start`。設定項目は `data/settings.json` の `features.dryRun`、`trading.mode`、`risk` など。添付READMEは実取引設定の途中で途切れており、完全な導入手順は確認できない。

## 変更履歴

- 2026-12-22: 初回登録
