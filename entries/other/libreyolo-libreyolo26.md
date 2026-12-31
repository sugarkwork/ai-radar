---
name: "LibreYOLO26"
genre: "other"
url: "https://github.com/LibreYOLO/libreyolo26"
repo: "LibreYOLO/libreyolo26"
license: "Apache-2.0"
stars: 320
language: "Python"
created: "2026-12-26"
updated: "2026-12-28"
forks: 19
open_issues: 5
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 5196
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/studio_yebisu/status/2138267029929132537"]
fetched_at: "2026-12-31T09:32:04.612040+00:00"
---

# LibreYOLO26

## 出来ること

- 検出、セグメンテーション、姿勢推定、回転物体検出、分類をサポートするYOLOモデル群。各タスクにn/s/m/l/xlの5サイズがある。

## 目的・背景

- READMEは、独自データでの学習を想定したモデル群と説明している。RF100-VL上でYOLO26を全サイズで上回るという比較結果も掲載されているが、ここではREADME記載の主張として扱う。

## 依存関係

- PythonライブラリLibreYOLOを使用する。READMEは`pip install libreyolo`を案内し、ONNX出力には`pip install "libreyolo[onnx]"`が必要としている。

## 実行条件

- READMEにはOS、Python版、GPU要件の明記を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install libreyolo`の後、`from libreyolo import LibreYOLO`、`model = LibreYOLO("LibreYOLO26m.pt")`、`result = model("image.jpg", save=True)`で画像推論を行う例がある。学習例は`model.train(data="dataset.yaml", epochs=100)`、ONNX出力例は`model.export(format="onnx")`。

## 変更履歴

- 2026-12-31: 初回登録
