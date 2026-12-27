---
name: "react-native-gifted-charts"
genre: "other"
url: "https://github.com/Abhinandan-Kushwaha/react-native-gifted-charts"
repo: "Abhinandan-Kushwaha/react-native-gifted-charts"
license: "MIT"
stars: 1377
language: "TypeScript"
created: "2021-07-30"
updated: "2026-12-02"
forks: 209
open_issues: 93
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 38
size_kb: 19209
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2124774965299839462"]
fetched_at: "2026-12-27T09:45:14.276303+00:00"
---

# react-native-gifted-charts

## 出来ること

- 棒、横棒、積み上げ棒、折れ線、面、円、ドーナツ、人口ピラミッド、レーダー、バブル、散布図、ローソク足チャートをReact Nativeで描画する。READMEは、データ変更時や読み込み時のアニメーション、クリック・スクロール、棒と折れ線の複合表示を機能として挙げている。ReactJS用の対応ライブラリでは、React Native向けに書いた同じコードでチャートを描画できるとREADMEが説明している。

## 目的・背景

- READMEは、少ないコードで多くのチャート機能を使い、データに動きを加えることをプロジェクトの目的として説明している。

## 依存関係

- README記載の導入コマンドではreact-native-gifted-chartsとreact-native-svgをインストールする。React Native 0.87未満ではreact-native-linear-gradient、Expoではexpo-linear-gradientの導入を案内している。数学・ロジックのユーティリティはgifted-charts-coreに含まれるとREADMEに記載がある。

## 実行条件

- READMEはReact Native CLIおよびExpoでの導入方法を掲載している。React Native 0.87未満ではグラデーション用ライブラリの追加が必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- React Native CLIでは `npm install react-native-gifted-charts react-native-svg`、Expoでは `npx expo install react-native-gifted-charts react-native-svg` を実行する。`react-native-gifted-charts`から `BarChart` などをimportし、例のように `<BarChart data={data} />` として利用する。面チャートはLineChartに `areaChart`、ドーナツチャートはPieChartに `donut` を指定する。

## 変更履歴

- 2026-12-27: 初回登録
