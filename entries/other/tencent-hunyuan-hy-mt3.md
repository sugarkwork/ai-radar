---
name: "Tencent Hy-MT3"
genre: "other"
url: "https://github.com/Tencent-Hunyuan/Hy-MT3"
repo: "Tencent-Hunyuan/Hy-MT3"
license: "unknown"
stars: 70
language: "Python"
created: "2026-11-13"
updated: "2026-11-24"
forks: 4
open_issues: 0
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 17
size_kb: 1375
archived: false
flags: ["unverified"]
risk_notes: "READMEは対応言語数を102とするが、言語の全リストと日本語の対応可否は提示部分で確認できない。比較性能の記述は作者による報告で、独立検証は未確認。ライセンスはGitHub APIでunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/TencentHunyuan/status/2125170622049485093"]
fetched_at: "2026-11-25T11:24:30.466107+00:00"
---

# Tencent Hy-MT3

> 出典の確認日時: 2026-11-25 11:23 UTC ～ 2026-11-25 11:24 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、Hy-MT3は1.8B、7B、30B-A3B（MoE）の翻訳モデル群で、翻訳指示への追従やゲームのローカライズ、画像翻訳を想定した機能を説明している。既定翻訳、用語指定、文体指定、ユーザー設定、区切り文字の保持、構造化データの翻訳についてプロンプト例がある。モデル配布先としてHugging Faceの各モデルページを案内している。性能比較はREADME記載の作者報告。

## 目的・背景

- READMEはHy-MT3をTencent Hy多言語翻訳モデルファミリーの第3世代と説明し、Hy-MT2の38言語から102言語へ対応範囲を広げたとしている。ゲームローカライズとOCRを介した画像翻訳も用途として挙げる。

## 依存関係

- 提示されたREADME部分では、モデル利用に必要なライブラリや依存関係を確認できない。

## 実行条件

- 提示されたREADME部分では、推論に必要なハードウェア、ソフトウェアバージョン、実行環境を確認できない。

対応言語: README記載では102言語。確認できたREADME部分には言語の全リストがない。（出典: https://github.com/Tencent-Hunyuan/Hy-MT3）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの翻訳指示例に従い、入力文、翻訳先言語名、必要なら用語・文体・書式制約を含む指示をモデルに渡す。具体的なロード方法や実行コマンドは提示されたREADME部分では確認できない。

## 公式論文とモデル配布先

- <https://arxiv.org/abs/2611.27673>
- <https://huggingface.co/tencent/Hy-MT3-1.8B>
- <https://huggingface.co/tencent/Hy-MT3-7B>
- <https://huggingface.co/tencent/Hy-MT3-30B-A3B>

## 変更履歴

- 2026-12-05: 初回登録
