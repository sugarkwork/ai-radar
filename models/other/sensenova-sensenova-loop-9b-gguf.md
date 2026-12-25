---
name: "SenseNova-Loop-9B-GGUF"
genre: "other"
url: "https://huggingface.co/sensenova/SenseNova-Loop-9B-GGUF"
model: "sensenova/SenseNova-Loop-9B-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "配布者は各形式のテンソル・メタデータ検査とMTP生成を報告しているが、このGGUFのデータセット精度と長文脈推論は未評価。524,288トークンはメタデータ上の値で、実用精度を保証しない。必要メモリは文脈長や実行時バッファで変わる。"
downloads: 112225
likes: 182
created: "2026-11-18"
updated: "2026-11-30"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2123402409368056145"]
fetched_at: "2026-12-25T04:07:13Z"
---

# SenseNova-Loop-9B-GGUF

## 出来ること

- テキスト生成と画像を入力したテキスト生成に対応するGGUF配布。各テキストファイルに1層のMTPヘッドを含み、対応するllama.cppで投機的デコードを設定できる。画像入力には共通のF16プロジェクターが別途必要。配布者は全4形式でMTP有効時にトークン生成を確認したと報告している。

## 目的・背景

- 公式SenseNova-Loop-9Bの指定リビジョンをGGUF化した配布。モデルは32のデコーダー層グループを保持し、56の論理層を実行する構成。量子化版はBF16から重要度行列を使わずに作成し、mHCルーティング・畳み込み・正規化の精度に敏感なテンソルはF32で保持したと配布者が説明している。

## 収録ファイル

- テキストモデルはBF16（18.420 GB）、Q8_0（9.799 GB）、Q5_K_M（6.669 GB）、Q4_K_M（5.819 GB）。いずれか1つを選ぶ。画像入力用のmmproj-SenseNova-Loop-9B-F16.ggufは0.918 GB。各テキストGGUFにトークナイザーとチャットテンプレートを内蔵。サイズはファイル容量で、KVキャッシュ等を含まない。

## 実行条件

- sensenova_loopアーキテクチャとMTPに対応したllama.cppビルドが必要。配布者の検証対象はPR #32588のコミット2683845da。コンテキストのメタデータは524,288、元の長さは262,144、YaRN係数は2。重みの量子化とKVキャッシュの精度は別設定。掲載例はCUDA向けで、他のGPU環境の速度や必要メモリは配布ページから確定できない。

対応言語: モデルカードの言語メタデータは英語・中国語。日本語の対応可否は不明。（出典: https://huggingface.co/sensenova/SenseNova-Loop-9B-GGUF/raw/main/README.md）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 互換性のあるllama-cliをPATHに置き、選んだGGUFのあるディレクトリで実行する。配布例は `CUDA_VISIBLE_DEVICES=0 llama-cli -m ./SenseNova-Loop-9B-Q4_K_M.gguf -ngl 99 -sm none -fa on -c 4096 --reasoning on --single-turn -n 512 -p "What is 13 times 7?"`。画像入力では `--mmproj ./mmproj-SenseNova-Loop-9B-F16.gguf --image ./image.png` を追加する。MTPサーバーはllama-serverに `--spec-type draft-mtp --spec-draft-n-max 3` を指定し、例では127.0.0.1:8080で待ち受ける。

## 変更履歴

- 2026-12-25: 初回登録
