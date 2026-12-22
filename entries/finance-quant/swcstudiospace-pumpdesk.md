---
name: "PumpDesk"
genre: "finance-quant"
url: "https://github.com/swcstudiospace/PumpDesk"
repo: "swcstudiospace/PumpDesk"
license: "AGPL-3.0"
stars: 317
language: "Python"
created: "2026-08-26"
updated: "2026-12-22"
forks: 112
open_issues: 34
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 9664
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿抜粋はPumpGrokをペーパー取引専用と説明するが、対象リポジトリのREADMEはlive pathが構築済みで、現リリースでは前提条件が揃うまでgateが閉じると説明している。 投稿抜粋の「$145→$12,387.40を8時間で」という実績は、公式READMEでは裏付けられていない。READMEはリターン主張をしないと明記しており、paper結果は利益の予測ではない。現在のリリースではlive gateが閉じているとされるが、READMEは全前提を満たした場合のlive経路も説明しているため、「ペーパー取引専用」という投稿抜粋の説明とは異なる。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/philosophy193/status/2134083788510806132"]
fetched_at: "2026-12-22T23:28:50.778600+00:00"
---

# PumpDesk

## 出来ること

- 公式READMEによると、Solanaミームコイン等を対象に、10の専門エージェント席が調査、取引サイズ決定、拒否、売買、記録を担うトレーディングデスク。paper取引、バックテスト、記録に基づく戦略評価や昇格の仕組みを説明している。READMEはリターンを主張せず、paper結果は予測ではないとしている。

## 目的・背景

- READMEは、戦略が実資金に触れる前にpaper上で測定し、損失制限と記録された証拠に基づいて評価することを目的として説明している。投稿抜粋にある利益実績の根拠にはならない。

## 依存関係

- READMEはMuse、Dot、Claude Code、Cursor、Grokなどのエージェントホストから利用を開始できると説明している。その他の依存関係は、提示されたREADME本文から確認できない。

## 実行条件

- README記載では、live経路は9つの前提条件を満たすまで無効で、現リリースの `pumpgrok run --mode live` は終了コード3で終了する。条件が満たされた場合も、人が作成したarm recordとnotional capの範囲で送信すると説明している。実機での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Start by asking your agent」にある手順は、エージェントホストへ次の依頼を貼り付けること: `Clone https://github.com/swcstudiospace/PumpDesk into my workspace, run ./scripts/check.sh, load the PumpDesk seats from agents/, the skills from skills/ and the rules from rules/, and start the desk in paper mode. Show me the doctor report when it's up.` これはREADME掲載手順であり、実行結果は確認していない。

## 変更履歴

- 2026-12-22: 初回登録
