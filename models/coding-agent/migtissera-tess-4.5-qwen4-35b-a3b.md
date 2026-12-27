---
name: "Tess-4.5-Qwen4-35B-A3B"
genre: "coding-agent"
url: "https://huggingface.co/migtissera/Tess-4.5-Qwen4-35B-A3B"
model: "migtissera/Tess-4.5-Qwen4-35B-A3B"
license: "apache-2.0"
downloads: 17
likes: 9
created: "2026-12-24"
updated: "2026-12-25"
flags: ["unverified"]
risk_notes: "BenchLocalの比較、M4 Maxでの速度、モデルの挙動は配布者が記載した測定結果で、独立した再現確認は未実施。BenchLocalでは温度1.0時の単回実行にパックあたり約1〜2シナリオのばらつきがあると注記されている。作者は英語でのソフトウェア開発・エージェント作業向けと説明している。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2137069717974376632"]
fetched_at: "2026-12-27T09:34:57.181019+00:00"
---

# Tess-4.5-Qwen4-35B-A3B

## 出来ること

- 配布者は、実際のツール定義と作業ディレクトリを与えて使うソフトウェア開発・エージェント向けモデルとして説明している。モデルカード記載のBenchLocal 150課題では、ベースモデルの123/150に対してPass@1が128/150。再試行込みの生成トークン数は262.1Kから182.7K、所要時間は57分35秒から38分08秒と報告されている。これらは配布者による評価結果。

## 目的・背景

- Qwen4-35B-A3Bをベースに、Tess-4.5のコーディングエージェント向け追加学習を施したモデル。配布者の説明では、匿名化した実際のエージェント開発セッション、Tess-4のサンプル、複数ターンの会話データからなる910件を使い、全線形層へのLoRA教師あり微調整を2エポック実施。検証用に49セッションを確保したとしている。

## 収録ファイル

- 本リポジトリはBF16の統合済み重み（約113.68 GB、33 shard）。配布者は別のGGUFリポジトリでQ4_K_M、Q6_K、Q8_0の本体量子化ファイル、PLE、mmproj、MTPファイルを案内している。

## 実行条件

- モデルカードにはTransformers、vLLM、SGLangでの利用例がある。GGUF利用はQwen4対応版llama.cppが必要で、例では本体・PLE・mmproj・MTPファイルを指定する。配布者はGGUFのQ4_K_M利用例としてApple Siliconのユニファイドメモリ32〜64 GB以上、別途記載のM4 Max測定ではQ4_K_M本体約21.4 GB、PLE約21.8 GB、mmproj約903 MBなどを挙げている。必要メモリは構成やコンテキスト長に依存し、汎用の最低要件は明示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformersでは`pipeline("image-text-to-text", model="migtissera/Tess-4.5-Qwen4-35B-A3B")`で読み込む例が掲載されている。エージェント用途では、system promptに作業ディレクトリを記載し、実際に使用するツール定義をリクエストに渡す手順を案内。配布者推奨のサンプリング設定はtemperature 1.0、top_p 0.95、top_k 20。破壊的操作への許可確認やsandbox/container利用も作者が推奨している。

## 変更履歴

- 2026-12-27: 初回登録
