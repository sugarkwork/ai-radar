---
name: "Muse-Glimmer 1.5 30B NVFP4 Uncensored — Basalt pack"
genre: "model-serving"
url: "https://huggingface.co/pfrdn/Muse-Glimmer-1.5-30B-NVFP4-Uncensored-Basalt"
model: "pfrdn/Muse-Glimmer-1.5-30B-NVFP4-Uncensored-Basalt"
license: "apache-2.0"
downloads: 60430
likes: 23
created: "2026-12-19"
updated: "2026-12-19"
flags: ["unverified"]
risk_notes: "配布者はRTX 5090でのテストと変換検証結果を記載しているが、独立した再現確認はしていない。ベンチマーク値は元のuncensoredモデルの評価として掲載されたもので、このBasalt packでの独立評価ではない。実利用時の性能や効果は未確認。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/aiaicreate/status/2135376222284825017"]
fetched_at: "2026-12-22T20:17:40Z"
---

# Muse-Glimmer 1.5 30B NVFP4 Uncensored — Basalt pack

## 出来ること

- 配布者のモデルカードでは、約29.6BパラメータのMuse Glimmer 1.5をNVFP4でBasalt向けにまとめたパックと説明されている。テキスト・画像・動画を入力し、テキストを出力する構成。音声入出力には対応しない。コーディング、複数段階のエージェント作業、推論、スキーマに基づくツール呼び出しなどは、上流モデルから継承する機能として記載されている。

## 目的・背景

- 配布者は、元のNVFP4チェックポイントからBasalt用の単一パックへ変換したものとしている。モデルカード記載の変換検証では、7セクションと2,931個のテンソルのバイト検査に合格し、エンジンのdry-runでmuseglimmer構成とDFlash-2仕様を認識したという。これらは配布者による報告で、独立に再現確認した結果ではない。

## 収録ファイル

- 主な配布物はMuse-Glimmer-1.5-30B-NVFP4-Uncensored.basalt。配布者の記載ではテキストモデル、perception encoder、tokenizer、DFlash-2 drafterを含み、サイズは17.982 GiB。README、Apache 2.0ライセンステキスト、元チェックポイントのUSAGE_POLICY.mdも列挙されている。

## 実行条件

- 配布者の記載では、Muse-Glimmer対応のBasaltビルドとNVIDIA Blackwell GPU（SM 12.0）が必要で、RTX 5090でテストしたとしている。実行例の設定はGPU 0、KV int8、最大コンテキスト262144、最大同時実行4、vision dynamic。実際の必要メモリや他GPUでの動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布物を取得した後、Basalt対応環境で `basalt serve Muse-Glimmer-1.5-30B-NVFP4-Uncensored.basalt` を実行する例がREADMEにある。配布者が元チェックポイント由来として推奨するサンプリング設定はtemperature=1.0、top_p=0.95、top_k=64。モデルカードはuncensored/abliterated版で安全拒否が弱められていると説明し、元モデルの安全性評価を変更後のモデルに当てはめないよう注意している。

## 変更履歴

- 2026-12-22: 初回登録
