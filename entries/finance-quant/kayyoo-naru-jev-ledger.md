---
name: "Jev Ledger"
genre: "finance-quant"
url: "https://github.com/kayyoo-naru/jev-ledger"
repo: "kayyoo-naru/jev-ledger"
license: "unknown"
stars: 0
language: "Python"
created: "2026-11-19"
updated: "2026-11-19"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 36
archived: false
flags: ["unverified"]
risk_notes: "READMEの利用例はChaseのPDF明細を対象としている。別の銀行のPDF形式への対応は確認できない。TypeSafe APIの無料クレジットは新規アカウント向けとの記載のみで、金額・期限・利用条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124133334456373652"]
fetched_at: "2026-12-26T14:11:09.790869+00:00"
---

# Jev Ledger

## 出来ること

- READMEによると、銀行明細を読み込み、Jevが取引の損益計算書上の分類と口座間振替かどうかを判断し、コードが計算と照合を行う。出力は損益計算書、貸借対照表、銀行キャッシュフロー、コントロールレポート、各数値の監査証跡。金額に応じた信頼度条件、振替の照合、月次変動の警告、レビュー済み項目や保存ルールの適用がREADMEに説明されている。これらはREADME記載の機能説明であり、独立した実機検証結果ではない。

## 目的・背景

- READMEは、Jevの回答に信頼度を付け、日付の読み取り・計数・選択式回答に弱点があると説明している。そこで、明細の完全性や期間の連続性をコードで確認し、金額に応じたレビュー、振替判定の照合、利用者の修正反映などを設ける構成としている。

## 依存関係

- READMEの実行例ではTypeSafe AIのJev用APIキーを環境変数TYPESAFE_API_KEYに設定する。Chase PDF明細を読む例ではpdfplumberのインストールを案内。サンプルデータの実行と--mockによるAPIキー不要のテスト例も記載されている。

## 実行条件

- README記載の実行例はPython 3のpython3コマンドを使用。入力はChaseの当座・貯蓄・クレジットカードPDF、または指定列を持つaccounts.csvとtransactions.csvのフォルダ。レポート通貨は既定でUSD、--base CADで切替可能とされる。対応OS、必要なPythonの最小バージョン、依存パッケージの全一覧はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `TYPESAFE_API_KEY`を設定する。2. サンプルを試す場合は`python3 jev_ledger.py sample/ --rules sample/rules.csv`、Chase PDFの場合は`pip install pdfplumber`後に`python3 jev_ledger.py ~/statements/*.pdf`を実行する。3. `jev_output/review_queue.csv`の`your_line`を記入し、`--reviews`で再実行する。4. 必要なルールを`suggested_rules.csv`からルールファイルへ移す。READMEには、APIキーなしで`--mock`を使う例もある。

## 変更履歴

- 2026-12-26: 初回登録
