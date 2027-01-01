---
name: "pixoo"
genre: "other"
url: "https://github.com/SomethingWithComputers/pixoo"
repo: "SomethingWithComputers/pixoo"
license: "unknown"
stars: 352
language: "Python"
created: "2022-01-12"
updated: "2026-11-21"
forks: 38
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 14603
archived: false
flags: ["unverified"]
risk_notes: "READMEのライセンス表示はCC BY-NC-SA 4.0ですが、measured情報ではGitHub API上のライセンスがunknownです。READMEの続きが入力に含まれていないため、依存関係・完全なインストール要件は確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2126284926257639900"]
fetched_at: "2027-01-01T10:16:50.118001+00:00"
---

# pixoo

## 出来ること

- Divoom Pixoo 64と通信するPythonライブラリです。描画バッファをディスプレイへ送る例、横長スプライトシートをフレーム単位で描画・進行する`FrameAnimatedImage`、ライブラリの多くのメソッドを呼び出せるRESTインターフェース、描画メソッドをGUI上で確認できる初期段階のシミュレーターがREADMEに記載されています。RESTインターフェースではローカル画像の読み込みは未対応です。

## 目的・背景

- Pixoo 64などWi-Fi対応ディスプレイとの通信を容易にするライブラリとして説明されています。READMEの電力表示例では、P1メーターから現在のkWhを読み、家庭の電力使用状況をグラフ表示します。

## 依存関係

- README本文の提示範囲では依存パッケージの記載を確認できません。

## 実行条件

- READMEはPixoo 64とPython 3.15、MacOS Golden Gateでテストしたと記載しています。フレームアニメーションの例は3 fpsで`push()`し、作者は5 GHz Wi-Fi環境で3〜4 fpsが実用可能だったと報告しています。より高いフレームレートはディスプレイ、ネットワーク状態、フレームごとの送信データ量に依存するとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では`Pixoo()`と`FrameAnimatedImage(pixoo, スプライトシート, フレーム幅, フレーム数)`を作成し、ループ内で背景と現在フレームを描画、次フレームへ進めて`pixoo.push()`します。例では`time.sleep(1 / 3)`で3 fpsに設定しています。シミュレーターは`Pixoo(..., simulated=True, simulation_config=SimulatorConfiguration(4))`のように有効化できます。

## 変更履歴

- 2027-01-01: 初回登録
