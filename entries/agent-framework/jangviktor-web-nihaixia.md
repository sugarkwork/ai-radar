---
name: "倪海厦skill · 经方中医AI"
genre: "agent-framework"
url: "https://github.com/jangviktor-web/nihaixia"
repo: "jangviktor-web/nihaixia"
license: "unknown"
stars: 4514
language: "Python"
created: "2026-04-14"
updated: "2026-12-11"
forks: 825
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 121661
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は《黄帝内经》71篇、本草345種、医案849例と述べる。対象リポジトリのREADMEは《黄帝内经》72篇、本草374種、構造化医案1,257例と叙事医案243例を記載している。 医療上の診断・助言への適性や効果は独立検証されていない。収録数は投稿とREADMEで相違する。投稿は《黄帝内经》71篇、本草345種、医案849例と述べる一方、READMEは72篇、374種、1,257例の構造化医案と243例の叙事医案を記載している。GitHub APIのlicenseはunknown。READMEのバッジはMulanPSL-2.0を表示しているが、LICENSE本文は今回の資料に含まれず、適用条件は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/bkdgiffug/status/2121347621650604228"]
fetched_at: "2026-12-12T13:30:09.517513+00:00"
---

# 倪海厦skill · 经方中医AI

## 出来ること

- READMEは、このAgent Skillが倪海厦の中医に関する知識をまとめ、六経辨証、経方の選択、症状の解釈などに使うものと説明している。機能表には本草・医案・鍼灸・《黄帝内经》なども挙げられている。これらはREADME記載の機能説明であり、医学的な妥当性や診断効果を独立に確認したものではない。

## 目的・背景

- READMEは、倪海厦の中医の考え方や講義などをAgent Skillとして利用できるよう整理したものと説明している。収録数は投稿の記述とREADMEの記述に相違がある。READMEには《黄帝内经》72篇、本草374種、構造化医案1,257例と叙事医案243例と記載されている。

## 依存関係

- READMEによると、自動検索にはPython 3.8以上が必要。Pythonがない場合はテキスト検索に切り替わると説明されている。

## 実行条件

- READMEにはOpenClawでのインストール例と、Skillディレクトリへ手動で配置する例がある。手動配置先の例としてOpenClaw、Claude Code、Codexが挙げられている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のOpenClawでの例：
```bash
openclaw skills install @jangviktor-web/nihaixia
```
手動配置の例：
```bash
git clone https://github.com/jangviktor-web/nihaixia.git
cp -r nihaixia/ ~/.openclaw/skills/nihaixia/
```

## 変更履歴

- 2026-12-12: 初回登録
