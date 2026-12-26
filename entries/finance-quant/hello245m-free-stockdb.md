---
name: "free-stockdb"
genre: "finance-quant"
url: "https://github.com/hello245m/free-stockdb"
repo: "hello245m/free-stockdb"
license: "MIT"
stars: 3328
language: "HTML"
created: "2026-05-08"
updated: "2026-12-16"
forks: 500
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 6
size_kb: 9182
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 対応OSについて、README冒頭はWindows・macOS・Alpine・manylinux版の公開を述べるが、要件表はWindows 7+／Windows 10+のみを記載。OS別の要件は確定できない。 READMEの実行条件に食い違いがあります。冒頭ではWindows・macOS・Alpine・manylinux版の公開を記載する一方、ハードウェア要件表のOS欄はWindows 7+／Windows 10+のみです。各OS版の個別要件は確定できません。同期データの完全性・適時性はデータ源に依存し、作者も利用者による評価を求めています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2124451070642618500"]
fetched_at: "2026-12-26T23:40:52.201594+00:00"
---

# free-stockdb

## 出来ること

- READMEによると、A株の株式・ETFについて日／週／月足、1／5／15／30分足および必要に応じたtickデータを扱い、前復权・後復权・不复权を切り替えてローカルで照会・計算できます。Python SDK、HTTP API、Excel／WPS、HTML、MCPの呼び出し方法を記載。39種類のテクニカル指標、5種類の指数計算、株式・業種・概念板块の照会、および金叉シグナルの計算例も掲載されています。機能・性能の説明はREADMEの作者記述で、独立した実測結果ではありません。

## 目的・背景

- 作者は、全市場データの取得・整形・復权・保存を戦略研究から分離し、同期済みデータをローカルで利用するためのエンジンとして説明しています。READMEでは増分同期、ローカル保存、同期後のオフライン照会・計算を掲げています。データの完全性や適時性は利用者が評価するよう記載されています。

## 依存関係

- README記載のC++コンポーネントのビルド要件はCMake 3.14以降、C++17コンパイラ、libcurl、OpenSSL開発パッケージです。WindowsはReleasesの事前ビルド版を使えば自前ビルド不要と説明されています。

## 実行条件

- READMEの開始手順は、データ更新ツールを実行して./dataへ同期し、stockdbを起動した後、Python／HTTP／Excel・WPS／Web／MCPからローカルデータを利用する流れです。作者はWindows、macOS、Alpine、manylinux版の公開を記載していますが、同じREADMEの要件表ではOS欄がWindows 7+（最低）／Windows 10+（推奨）のみです。各OSの具体的な要件は不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「两分钟开始」記載：1) ReleasesからWindows版を取得、2) データ更新ツールを実行、3) データを./dataへ同期、4) stockdbを起動、5) Python、HTTP、Excel／WPS、WebまたはMCPからローカルデータを照会します。READMEには同期後の増分更新と、オフライン時の照会・回測・計算も記載されています。

## 変更履歴

- 2026-12-26: 初回登録
