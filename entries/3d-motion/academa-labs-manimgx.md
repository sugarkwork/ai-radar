---
name: "ManimGX"
genre: "3d-motion"
url: "https://github.com/academa-labs/manimgx"
repo: "academa-labs/manimgx"
license: "MIT"
stars: 3128
language: "Python"
created: "2026-10-05"
updated: "2026-12-14"
forks: 227
open_issues: 51
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 95
size_kb: 159444
archived: false
flags: ["unverified"]
risk_notes: "速度比較はREADMEの作者報告であり、独立検証は未実施。Manim CE APIとの互換性の網羅範囲はREADMEでは不明。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134515890444251529"]
fetched_at: "2026-12-21T09:13:35.989448+00:00"
---

# ManimGX

## 出来ること

- READMEによると、Manim CEのAPIを用いたPythonコードから2D・3Dアニメーションを生成する。曲面、メッシュ、カメラ移動、数式、音声との同期を扱い、manimgx inspectで絵コンテや2D配置を確認できる。ブラウザーではPyodideとWebGPUを使用する。

## 目的・背景

- Rustとwgpuの描画エンジンを使い、エージェントが作成したPythonシーンを動画にする構成。作者はApple M4 Proで5シーンを比較した結果をREADMEに掲載している。性能は環境やシーンに依存する。

## 依存関係

- Python版はPython 3.13以上。READMEではフォント、組版、動画エンコードを同梱すると説明している。ブラウザー版はnpm経由で導入し、PyodideとWebGPUを使用する。LaTeXの別途インストールは不要とされる。

## 実行条件

- READMEのpip導入対象はmacOS、Linux、Windows。ブラウザーへの埋め込みにはWebGPUを使用する。GPUの具体的な対応要件は添付READMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- pip install manimgx を実行する。READMEのHello3D例をscene.pyとして保存し、manimgx render scene.py を実行する。READMEではHello3D.mp4が出力されると説明している。

## 変更履歴

- 2026-12-22: 初回登録
