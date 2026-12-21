---
name: "HY-Motion 1.0"
genre: "3d-motion"
url: "https://github.com/Tencent-Hunyuan/HY-Motion-1.0"
repo: "Tencent-Hunyuan/HY-Motion-1.0"
license: "unknown"
stars: 2807
language: "Python"
created: "2025-12-29"
updated: "2026-11-13"
forks: 246
open_issues: 12
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 21286
archived: false
flags: ["unverified"]
risk_notes: "READMEではGPUメモリの目安にプロンプト処理用LLMの必要量を含めていない。日本語入力の直接対応は不明。ライセンス条件は添付READMEから確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/Y0urDumble/status/2134733995405377559"]
fetched_at: "2026-12-21T06:15:11.903466+00:00"
---

# HY-Motion 1.0

## 出来ること

- 文章による動作指示から、骨格ベースの3D人体アニメーションを生成する。ローカルCLIによる一括推論とGradioによる対話操作を提供する。動物、複数人の相互作用、衣服や外見、カメラ、シームレスループやその場での動作はREADMEで非対応とされている。

## 目的・背景

- Tencent HunyuanがDiffusion TransformerとFlow Matchingを用いて開発したテキストから人体モーションへの生成モデル。作者は指示追従性と動作の自然さの改善を報告している。標準版と軽量版が公開されている。

## 依存関係

- PyTorch、Git LFS、requirements.txtに記載されたパッケージ、学習済み重みが必要。LLMによる動作時間推定とプロンプト書き換えを使う場合は、対応するホストまたはローカルチェックポイントを設定する。

## 実行条件

- 公式READMEはmacOS、Windows、Linuxを対応OSとして挙げる。GPUメモリの最小目安は標準版26GB、Lite版24GB。LLM用メモリは別途必要。英語の動作指示を推奨し、最適な結果には60語未満を推奨する。省メモリ設定ではシード数1、30語未満、5秒未満を案内している。

対応言語: モーション指示は英語を推奨。その他の言語にはText2MotionPrompterによる書き換えを案内している。（出典: https://github.com/Tencent-Hunyuan/HY-Motion-1.0）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式サイトからPyTorchを導入し、リポジトリをcloneする。git lfs pull と pip install -r requirements.txt を実行し、ckpts/README.mdに従って重みを取得する。LLM設定を省く場合は python3 local_infer.py --model_path ckpts/tencent/HY-Motion-1.0 --disable_duration_est --disable_rewrite を使用する。GUIは python3 gradio_app.py で起動する。

## 変更履歴

- 2026-12-21: 初回登録
