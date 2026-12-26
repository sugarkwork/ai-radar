---
name: "Panda Panda Panda"
genre: "coding-agent"
url: "https://github.com/mvanhorn/panda-panda-panda"
repo: "mvanhorn/panda-panda-panda"
license: "MIT"
stars: 111
language: "Python"
created: "2026-12-11"
updated: "2026-12-23"
forks: 14
open_issues: 4
commits_30d: 69
commit_cadence: "daily"
commits_90d: 69
size_kb: 12260
archived: false
flags: ["unverified"]
risk_notes: "READMEはv1.1.0の案内だが、候補投稿はv1.1.1を記載。ここで確認できたREADMEの手順・機能説明はv1.1.0の記載に基づく。ライブアシスタント連携、実Claudeエクスポート、Bambu Studio往復、物理的な適合はREADMEで未検証とされている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2136775575847264345"]
fetched_at: "2026-12-26T18:33:23.829333+00:00"
---

# Panda Panda Panda

## 出来ること

- READMEでは、Bambu Labプリンター向けに、AMSのフィラメント情報確認、Gridfinity等の部品設計、HueForgeレリーフ作成、FDM印刷性チェック、ベッド配置、Bambu Studioでのスライス、組み立てガイド生成などを行うツールキットと説明されている。READMEは、ライブアシスタント連携や実機での適合を未検証としている。

## 目的・背景

- 手持ちのプリンター、フィラメント、金具、寸法に合わせて部品を設計し、印刷前に適合を確認することを目的としている。Claude CodeやCodex向けのローカルスキルと、ブラウザーエディターを案内している。

## 依存関係

- READMEによると、コアスクリプトはPython 3.9以上の標準ライブラリを使用する。ヘッドレススライスにはbambu_studio、LAN経由のライブプリンター状態・AMS情報取得などにはbambu_cliが必要。cua_driverはmacOS用の任意GUIツール。エディター、サービス、ソルバーにはPython 3.12の任意依存関係がある。

## 実行条件

- READMEの導入手順はリポジトリをcloneして`./install.sh`を実行し、Claude CodeまたはCodexでスキルを使う流れ。既定プリンターはP2Sで、`PANDA_PRINTER`で対応機種を指定できる。`doctor`コマンドで3つのコアバイナリの有無を確認できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`git clone https://github.com/mvanhorn/panda-panda-panda.git`、`cd panda-panda-panda`、`./install.sh`。続けて必要に応じて`PANDA_PRINTER`を設定し、`python3 scripts/bambu_preflight.py doctor`を実行する。

## 変更履歴

- 2026-12-26: 初回登録
