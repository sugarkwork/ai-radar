---
name: "jev-skill-router"
genre: "coding-agent"
url: "https://github.com/shimo4228/jev-skill-router"
repo: "shimo4228/jev-skill-router"
license: "MIT"
stars: 23
language: "Python"
created: "2026-09-21"
updated: "2026-10-10"
forks: 4
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 215
archived: false
flags: ["unverified"]
risk_notes: "作者の1週間の shadow mode 観測では、提案539件のうち同じセッションで提案スキルが呼ばれたのは28件（約5%）。作者は自身の環境から削除したと報告している。これは作者の環境・計測方法での結果で、他環境での効果を示すものではない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2135005221445091352"]
fetched_at: "2026-12-21T16:42:33.985247+00:00"
---

# jev-skill-router

## 出来ること

- Claude Code の各プロンプトを Hook で受け取り、インストール済みスキル一覧から Jev に候補を判定させて結果を記録する。shadow mode では判定を記録するだけで、inject mode では Claude Code に1行のヒントも渡す。いずれのモードでも全スキルを見て最終選択するのは Claude Code。README には判定ログを Claude Code のセッション記録と照合するスクリプトも記載されている。これらはREADMEに記された設計・機能であり、一般環境での効果を保証するものではない。

## 目的・背景

- TypeSafe のスキル提案 cookbook を Claude Code Hook として実装し、判断ログと実際のスキル呼び出しを照合する試み。作者は自身のスキル構成で1週間 shadow mode を使い、提案がエージェントの選択を変えたか判別しにくかったため、自身の環境から削除したと報告している。固定手順のパイプラインで Jev を判断箇所に使う方が効果を測りやすい、というのが作者の所見。

## 依存関係

- README によると Python 3.10 以上、Python 標準ライブラリのみ。TypeSafe API の有料 API キーが必要。

## 実行条件

- Claude Code の Hook として利用する。README は Jev モデル `jev-1.13.0` を作者の観測条件として記載している。shadow mode が既定で、inject mode では Claude Code にヒントを追加する。作者の観測は2026-09-21から2026-09-28、自身の52〜66スキルの構成、入力プロンプトは日本語。

対応言語: READMEに記載された作者の観測では日本語プロンプトを使用。これ以外の対応言語や機能全般の日本語対応範囲はREADME抜粋から確認できない。（出典: https://github.com/shimo4228/jev-skill-router）
日本語対応: 作者の観測で日本語プロンプトを使用したことは確認できる。一般的な日本語対応を示す仕様記載は確認できない。（出典: https://github.com/shimo4228/jev-skill-router）

## 最短手順

- README の設計説明に沿った流れ: 1) 利用者の user skills、有効な plugin skills、作業ディレクトリから Git root までの project skills を候補一覧にする（`disable-model-invocation: true` のスキルは除外）。2) Hook で Jev に候補一覧とプロンプトを渡し、choice による全候補の順位付けと3つの noul 判定を行う。平均 gate が0.30未満ならそこで終了。3) 上位3候補について説明文と `SKILL.md` 全文を使い、choice と候補ごとの noul 判定で絞り込む。最良 fit が0.30未満なら提案しない。4) shadow mode では判定を非同期で記録し、inject mode では1行のヒントも渡す。5) 必要に応じ `evals/shadow_join.py` で判断ログと Claude Code のセッション記録を照合する。ここに記した手順はリポジトリREADMEの説明に基づき、独立した実行確認はしていない。

## 変更履歴

- 2026-12-22: 初回登録
