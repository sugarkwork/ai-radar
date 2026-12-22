---
name: "NeuDecide: A tiny decision model that turns speech into actions"
genre: "article"
url: "https://www.neuphonic.com/blog/neudecide"
published: "2026-10-08"
flags: ["unverified"]
risk_notes: "元投稿の Raspberry Pi Zero、15ドル、512MB RAM、2種類の200MBモデルという構成は対象記事では確認できない。記事の測定対象は Raspberry Pi 5 で、43MBは意思決定モデルのサイズ。音声生成モデルを含む音声エージェント全体の性能は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2134552138856710647"]
fetched_at: "2026-12-21T07:06:36.603051+00:00"
---

# NeuDecide: A tiny decision model that turns speech into actions

## テーマ

- Neuphonic の Sohaib Ahmad が、音声とツール定義から文字起こしを介さずに構造化されたツール呼び出しを生成する NeuDecide を解説する。記事によると、音声エンコーダー、ツールエンコーダー、逐次デコーダーの3つの ONNX グラフを使用する。ツールは JSON Schema で定義する。

## 著者の主張

- 著者の q4 版ベンチマークでは、Raspberry Pi 5 の単一 CPU スレッドで呼び出し生成206ms、ロード499ms、ピークRAM 146MB。モデルファイルは約43MB。用途としてロボットの音声制御や問い合わせの振り分けを挙げる。雑音でも呼び出しが発生するため、音声区間検出や無動作ツールの追加を推奨している。

## 裏取り・注意点

- 公式READMEで Python 3.10–3.13、初回のモデル取得とキャッシュ、ONNX Runtime によるローカル推論、JSON Schema の指定方法、Apache 2.0 表記を確認。READMEの手順は pip install neudecide で導入し、NeuDecide.from_pretrained() でロード、generate() に WAV とツール定義を渡す。固定値の引数には enum を使う。音声入力は最大30秒、ツール定義は1,536トークン、出力は128トークンまで。公式資料では音声入力は英語限定。OS別の対応条件はREADMEで確認できなかった。記事の速度は Pi 5 での開発元測定であり、元投稿の Pi Zero の結果として扱えない。実機での動作・再現性は未確認（unverified）。

対応言語: NeuDecide の音声入力は英語のみ。音声からツール呼び出しを生成する用途に関する制限。（出典: https://github.com/neuphonic/neudecide）
日本語対応: 公式資料の英語限定という明示的な制限により、対象モデルの日本語音声入力は非対応。（出典: https://www.neuphonic.com/blog/neudecide）

## 出典

- 対象記事 https://www.neuphonic.com/blog/neudecide
公式README https://github.com/neuphonic/neudecide
公式モデルカード https://huggingface.co/neuphonic/neudecide
公式デモ https://huggingface.co/spaces/neuphonic/neudecide

## 変更履歴

- 2026-12-22: 初回登録
