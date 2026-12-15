---
name: "Inkling-2-Mini Weight-Space Programming"
genre: "other"
url: "https://huggingface.co/jstarks/Inkling-2-Mini-Weight-Space-Programming"
model: "jstarks/Inkling-2-Mini-Weight-Space-Programming"
license: "apache-2.0"
downloads: 3115
likes: 4
created: "2026-11-21"
updated: "2026-11-24"
flags: ["unverified"]
risk_notes: "30.8秒での生成時間やベンチマーク結果は配布者のREADME記載で、独立した再現確認はしていない。実用性・再現性は未確認。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/rS_alonewolf/status/2127507963934073296"]
fetched_at: "2026-12-15T08:10:59Z"
---

# Inkling-2-Mini Weight-Space Programming

## 出来ること

- 作者のREADMEは、thinkingmachines/Inkling-2-Mini向けに勾配降下を使わず合計6.32 MBのrank-8 GGUF LoRAアダプター2個を作成し、用途に応じて切り替える構成を説明している。README記載の155課題比較では、軽量2アダプター構成が136/155、ベースが133/155で、思考途中の打ち切りはそれぞれ0/155、7/155と報告されている。これらは作者の報告値である。

## 目的・背景

- Weight-Space Programming（WSP）として、モデルの内部活性を用いた閉形式の重み編集で、推論時の思考終了やターミナル操作を調整する試み。作者は生成に30.8秒かかり、勾配降下を使わなかったと記載している。

## 収録ファイル

- READMEによると、リポジトリには約32 MiBの実行用ファイル、ルーター、トークナイザー、ベンチマークと再現用スクリプトが含まれ、6.32 MBのアダプターを収録する。実行時にはベースGGUF（UD-IQ3_XXS）をUnslothのリポジトリから取得する構成と説明されている。

## 実行条件

- README記載の軽量構成では、Inkling-2アーキテクチャに対応したllama-server（Unsloth版またはmainline llama.cpp）とPython依存パッケージが必要。作者は12 GB GPUでの実行例を示し、KVキャッシュ設定なども記載している。実環境での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEのQuickstartは、`pip install -r requirements.txt`で依存関係を入れ、`hf download jstarks/Inkling-2-Mini-Weight-Space-Programming --local-dir ./inkling2-wsp-lite`でファイルを取得してディレクトリへ移動し、対応する`llama-server`をPATH上または`./llama.cpp/`に置いたうえで`python run_inkling2_lite.py`を実行する手順を示す。対話実行は`python run_inkling2_lite.py --chat`、ベース構成への切り替えは`python run_inkling2_lite.py --mode base`。これは対象モデルのREADMEに掲載された手順で、実用・再現性は未確認。

## 変更履歴

- 2026-12-15: 初回登録
