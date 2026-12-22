---
name: "keytremor"
genre: "other"
url: "https://github.com/ds-kimi/keytremor"
repo: "ds-kimi/keytremor"
license: "MIT"
stars: 801
language: "Python"
created: "2026-12-14"
updated: "2026-12-21"
forks: 68
open_issues: 3
commits_30d: 23
commit_cadence: "daily"
commits_90d: 23
size_kb: 16441
archived: false
flags: ["unverified"]
risk_notes: "unverified。著者1人・MacBook Air M5での結果。93.0%は言語モデル補正後の著者報告値で、独立実測と実用・再現性は未確認。別人・別日・M1〜M4での性能は不明。投稿で言及された検出・防護ツールの有効性は添付範囲では確認できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2134153118120357978"]
fetched_at: "2026-12-22T13:45:04.105635+00:00"
---

# keytremor

## 出来ること

- 著者によると、加速度計とジャイロスコープの振動からキーを推定し、言語モデルで文字列を補正する研究用PoC。通常のゲームではブラウザーからキー押下時刻を取得する。

## 目的・背景

- 内蔵センサーから入力内容が推定されるリスクを評価する。著者の評価は同一人物・同一端末のセッションを分離したもの。補正後93.0%という報告値には言語モデルとテスト時適応が含まれる。

## 依存関係

- READMEではPython 3.11以上、Xcode Command Line Tools、PyTorch、scikit-learnを記載。Swift製の補助プログラムを使用する。

## 実行条件

- Apple Silicon MacBook。著者はMacBook Air M5、macOS 26.6.2および27.3でセンサーを確認したと報告。M1〜M4は未検証。録音データはローカルのdata/に保存されると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEでは環境構築後にローカルのゲームを起動し、本人の入力で学習して推定結果を確認する流れを案内。入力内容を扱うため、許可された端末と本人のデータで評価する。

## 変更履歴

- 2026-12-22: 初回登録
