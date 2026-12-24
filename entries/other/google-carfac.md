---
name: "CARFAC"
genre: "other"
url: "https://github.com/google/carfac"
flags: ["unverified"]
risk_notes: "元投稿のアニメーション制作でこのリポジトリが使われたこと、動画内の波形・周波数スペクトルが実際の音声から計算されたこと、解剖学的動作の表示方法はREADMEでは確認できない。"
repo: "google/carfac"
stars: 149
forks: 50
open_issues: 10
size_kb: 37293
language: "Jupyter Notebook"
created: "2013-07-18"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 3
commits_90d: 10
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/thegreatest_sv/status/2135802220662939850"]
fetched_at: "2026-12-24T12:26:23.612421+00:00"
---

# CARFAC

## 出来ること

- 蝸牛モデルCARFACを、モノラル・ステレオ・マルチチャンネル入力向けの効率的な音声処理器として実装する。MatlabとC++の実装に加え、Stabilized Auditory Image（SAI）とpitchogram表現の計算コードを含む。

## 目的・背景

- CAR-FACはcascade of asymmetric resonators with fast-acting compressionの略称。詳細なソフトウェア設計の説明先としてREADMEはCARFAC_Design_Doc.txtを案内している。

## 依存関係

- READMEによると、Matlab実装はツールボックスに依存しない。C++実装のビルドにはEigenが必要で、テストにはGoogle C++ Testing Frameworkも必要。

## 実行条件

- READMEにはMatlab実装とC++実装の存在が記載されている。C++ライブラリのビルドとテスト実行についてはcpp/SConstructを参照するよう案内されている。OSや対応バージョンの記載はREADME内で確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- C++版をビルドする場合は、READMEが案内するcpp/SConstructを確認し、SConsを使ったビルド手順に従う。Matlab版はツールボックス不要とされているが、具体的な実行例はREADMEに記載されていない。

## 変更履歴

- 2026-12-24: 初回登録
