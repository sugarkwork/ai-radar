---
name: "无限N代 · dsh-infinite-gen-n"
genre: "coding-agent"
url: "https://github.com/Minglink/dsh-infinite-gen-n"
repo: "Minglink/dsh-infinite-gen-n"
license: "unknown"
stars: 5567
language: "JavaScript"
created: "2026-11-14"
updated: "2026-12-21"
forks: 1132
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2538
archived: false
flags: ["unverified"]
risk_notes: "READMEのライセンスバッジは「非商業」と示すが、取得情報ではライセンスが不明。利用条件の詳細は確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Chenfacai0/status/2134344007367168386"]
fetched_at: "2026-12-21T18:10:25.303657+00:00"
---

# 无限N代 · dsh-infinite-gen-n

## 出来ること

- READMEによると、DeepSeek Harness向けに複数のプロンプトモード、入力正規化、拒否時の再アンカー、宿主側パッチなどを提供する拡張。READMEはDeepSeek V4.1-Flash (1214)への適合やテスト結果も主張しているが、これらは作者記載の結果であり、独立検証ではない。

## 目的・背景

- READMEは、DeepSeek Harness上でモデルに完全な成果物を出力させることを目的として説明している。拒否や安全上の制約を弱める機能を含むとの記載がある。

## 依存関係

- README記載の対象はDeepSeek Harness 0.2.0-rc.1〜0.3.0-rc.4。インストール手順はWindows向けPowerShellとmacOS/Linux向けシェルを掲載し、DSH内蔵pnpmを使うと説明している。

## 実行条件

- READMEの手順ではDeepSeek Harnessを完全終了してからインストールし、起動後に「无限N代 → 破甲层 → 一键破甲」を実行して再起動する。READMEによると、続けてAgentプリセットを選ぶか「验证」画面からモードを切り替える。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のWindows手順: PowerShellで `(irm https://raw.githubusercontent.com/Minglink/dsh-infinite-gen-n/main/install.ps1).TrimStart([char]0xFEFF) | iex` を実行。DSHを起動し、「无限N代 → 破甲层 → 一键破甲」を押して再起動後、Agentプリセットでモードを選択する。READMEはmacOS/Linux向けに `curl -fsSL https://raw.githubusercontent.com/Minglink/dsh-infinite-gen-n/main/install.sh | bash` も掲載している。

## 変更履歴

- 2026-12-22: 初回登録
