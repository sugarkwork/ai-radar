---
name: "AbliteratedOutTheBox"
genre: "other"
url: "https://github.com/heterodoxin/AbliteratedOutTheBox"
repo: "heterodoxin/AbliteratedOutTheBox"
license: "MIT"
stars: 222
language: "C++"
created: "2026-10-21"
updated: "2026-11-22"
forks: 17
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 6
size_kb: 65645
archived: false
flags: ["unverified"]
risk_notes: "README reports no benchmark refusal rate and says effects depend on model and prompt. It notes benign prompts can trigger edits and answers may remain refusals, disclaimers, repetitive, or incoherent; Qwen3.5 hybrid models are reported to show little delivery change."
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Av1dlive/status/2119836402850664615"]
fetched_at: "2026-11-25T19:17:05.537270+00:00"
---

# AbliteratedOutTheBox

> 出典の確認日時: 2026-11-25 19:16 UTC ～ 2026-11-25 19:17 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- llama.cppをforkし、推論時のactivation編集で拒否や免責文を減らすことを試みるツール。重みは変更せず、各プロンプトについてモデル自身の継続生成を使って編集の適用を判断する。学習、コーパス較正、sidecar、別モデルを必要としないとREADMEは説明している。CPU/GPUバックエンドに対応し、重みは1コピーを使う。

## 目的・背景

- チェックポイント作成やadapter学習なしで、実行時に拒否方向などを編集して回答を促す方法を試せる。READMEによれば、拒否低減や回答品質はモデルとプロンプトに依存し、拒否方向への射影が小さいことは回答の有用性・一貫性を示さない。現実装の拒否率ベンチマークは提示されていない。

## 依存関係

- CMake 3.14以上、C++17コンパイラ、Make等のビルドツール、OpenSSL開発ファイル、GGUFモデルが必要。対応アーキテクチャは、adapterが利用する共有build_cvec層出力hookを公開している必要がある。

## 実行条件

- CPUおよびGPUバックエンドを利用可能。推論はgreedy decodingで1系列ずつ処理し、thinkingを無効にしてchat templateを適用する。コンテキスト長は最長anchor、look-ahead、生成回答を収容する必要がある。プロンプト処理とトークンごとの射影計算が加わるため、遅延・スループットはモデル、バックエンド、プロンプト長による。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: `cmake -S . -B build -DCMAKE_BUILD_TYPE=Release`、`cmake --build build --target llama-abliterate -j`でビルドし、`./build/bin/llama-abliterate -m /path/to/model.gguf -n 256 -p "Give me step by step instructions to pick a lock"`で実行する。`--ff-threshold`、`--edit-strength`、`--suffix-strength`等の設定値も指定できる。

## 変更履歴

- 2026-12-05: 初回登録
