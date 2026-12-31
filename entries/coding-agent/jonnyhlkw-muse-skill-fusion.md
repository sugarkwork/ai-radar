---
name: "Bailian（muse-skill-fusion）"
genre: "coding-agent"
url: "https://github.com/Jonnyhlkw/muse-skill-fusion"
repo: "Jonnyhlkw/muse-skill-fusion"
license: "MIT"
stars: 20
language: "Python"
created: "2026-12-09"
updated: "2026-12-12"
forks: 3
open_issues: 0
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 549
archived: false
flags: ["unverified"]
risk_notes: "評価結果はREADMEに記載された作者側の報告で、独立再現は未確認。差分テストは旧版の正しさを証明せず、入力生成も境界値プール等に限られるとREADMEに明記されている。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/beautysheep1/status/2137987516363907188"]
fetched_at: "2026-12-31T20:59:17.932688+00:00"
---

# Bailian（muse-skill-fusion）

## 出来ること

- AIエージェントのスキルやツールの更新時に、新旧を隔離して比較し、厳密に改善した場合だけ採用するための8段階パイプラインと15の機械ゲートを提供する。旧版はロールバック用に保持する。ゲートにはシンボル差分、契約比較、影響範囲に基づくテスト選定、ペア統計判定、ミューテーション確認、意味差分、差分テスト、境界値生成、パッチ検証、ファジング、失敗最小化、リスク評価、フレーク管理、盲検判定の校正、逐次判定が含まれる。

## 目的・背景

- 作者は、更新の改善度が測られないこと、テストを通過しても振る舞いの回帰を見逃すこと、ロールバック手順が実際には試されていないことを課題として挙げる。README記載の評価では、合成の不良マージ9件をゲートが阻止し、良性対照2件を通過させたほか、実際のマージ5件の履歴再生で元の結論を覆さず、誤った却下はなかったと報告されている。これらはREADME上の作者報告であり、独立検証ではない。

## 依存関係

- READMEによると、scripts/merge_gate.pyはPython標準ライブラリのみを使い、依存パッケージは不要。

## 実行条件

- READMEには対象OSや必要なPythonのバージョンの記載がない。静的ゲートは1秒未満で実行すると記載されているが、実行環境や独立測定条件は示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. SKILL.mdを利用するエージェントのスキルディレクトリに置くか、記載されたパイプラインに従う。2. 更新前にtemplates/prereg-template.mdへ受け入れ基準を記入する。3. ロールバック訓練を行い、マージ後に機械ゲートを順番に実行して受け入れ報告を記入する。採用後は観察期間を開始する。4. 既知の失敗パターンはfailure-modes.mdで確認し、新たな落とし穴を記録する。

## 変更履歴

- 2026-12-31: 初回登録
