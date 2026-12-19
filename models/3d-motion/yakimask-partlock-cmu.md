---
name: "PartLock-CMU"
genre: "3d-motion"
url: "https://huggingface.co/Yakimask/PartLock-CMU"
model: "Yakimask/PartLock-CMU"
license: "apache-2.0"
downloads: 0
likes: 3
created: "2026-11-13"
updated: "2026-11-13"
flags: ["unverified"]
risk_notes: "リアルタイム実行にはNVIDIA GPUとCUDAが必要とモデルカードに記載されています。CMUにない動作や複数動作を一つのキャプションに混ぜた場合の生成品質、リターゲット結果、実用上の再現性は独立に確認していません。CMUデータは商用製品に含められる一方、変換後を含めデータ自体の再販売は禁止とモデルカードが説明しています。"
type: "model"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Machinedelusion/status/2122013508795855100"]
fetched_at: "2026-12-19T16:19:32+00:00"
---

# PartLock-CMU

## 出来ること

- 公式モデルカードでは、短い英語キャプションから全身の3Dモーションを継続生成し、生成中にキャプションを切り替えられると説明されています。切り替えは4フレームごとの次のステップで反映され、それまでの動きを文脈として保つ設計です。出力は30 fpsの22関節スケルトンで、キャラクターリグへのリターゲットは利用者側で行います。

## 目的・背景

- 作者はCMU Motion Capture Databaseの動作記述に沿ったテキストからモーションを生成するモデルとして公開しています。モデルカードによると、学習にはCMUの2,308クリップを使用し、HumanML3DおよびAMASSのデータや重みは使用していません。標準的なCMU限定テキスト・モーションベンチマークがなく、他データセットで学習したモデルとの数値比較はできないと説明されています。

## 収録ファイル

- モデルカード記載の収録物は、generator.safetensors、tokenizer.safetensors、正規化用Mean.npyとStd.npy、リアルタイムサーバーとページを含むlive/、motion.npzを生成するgenerate.py、モデルと学習パイプラインを含むcode/、CMUクリップ名と動作記述のdata/cmu_files.csvです。CMUのモーションデータ本体はリポジトリに含まれません。

## 実行条件

- リアルタイムデモにはNVIDIA GPUとCUDAが必要とモデルカードに記載されています。作者の記載ではRTX 3060（12 GB）で1ステップ（4フレーム）35〜38 msでした。CLIP ViT-B/32を実行時に別ライセンスの下で取得します。モデルカードは英語キャプションのみ対応とし、CMUにない動作や複数動作を混ぜたキャプションでは品質が低下しやすいこと、出力スケルトンのリターゲットが必要なことを制限として挙げています。

対応言語: 英語のキャプション入力。モデルカードは英語のみ対応と記載。（出典: https://huggingface.co/Yakimask/PartLock-CMU）
日本語対応: 日本語UIの説明はあるが、モーション生成用キャプションは英語のみ対応とモデルカードに記載。日本語キャプション対応の根拠は確認できない。（出典: https://huggingface.co/Yakimask/PartLock-CMU）

## 使い方

- 公式モデルカードの手順：依存関係を `pip install -r requirements.txt` で導入し、`python live/live_server.py` を実行して `http://localhost:8765` を開きます。Windowsでは `live/start_windows.bat` を起動する方法も記載されています。ファイル出力は `python generate.py --sec 4 --out motion.npz "walk" "Wave" "run/jog" "jump"` を実行します。各キャプションを指定秒数ずつ使い、連続したモーションを30 fpsのNPZに出力すると説明されています。

## 変更履歴

- 2026-12-19: 初回登録
