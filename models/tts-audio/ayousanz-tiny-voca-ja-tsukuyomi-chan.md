---
name: "Tiny Voca Japanese — つくよみちゃん"
genre: "tts-audio"
url: "https://huggingface.co/ayousanz/tiny-voca-ja-tsukuyomi-chan"
model: "ayousanz/tiny-voca-ja-tsukuyomi-chan"
license: "other"
flags: ["unverified"]
risk_notes: "作者のREADMEには、人による試聴と実ブラウザでの確認が未完了と記載されています。掲載された速度値は作者側のRyzen 9 5900X・4スレッド・50文のwarm推論値で、独立実測ではありません。"
downloads: 0
likes: 9
created: "2026-11-19"
updated: "2026-11-19"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/FumiShingai/status/2123867925761372384"]
fetched_at: "2026-12-26T04:32:44Z"
---

# Tiny Voca Japanese — つくよみちゃん

## 出来ること

- 日本語テキストから24 kHz・モノラル音声を生成する小型TTSモデル。モデルカードはPyTorchとONNXに対応し、pyopenjtalk-plusを使った音素・アクセント・句境界の処理を記載しています。作者の公開値は459万パラメータ、PyTorch推論資産18.42 MB、ONNX一式21.88 MBです。

## 目的・背景

- Tiny Vocaを日本語化し、つくよみちゃんコーパス（CV.夢前黎）の音声を使った非公式モデルとして公開されています。作者はローカルCPUで動作し、APIキー不要と説明しています。

## 収録ファイル

- モデルリポジトリにはモデル資産のほか、README.md、LICENSE、LICENSE_CODE、EVALUATION.json、RELEASE_MANIFEST.json、SHA256SUMS、dictionary-assets.jsonが掲載されています。

## 実行条件

- 作者の案内ではGit、uv、Python 3.11以上が必要です。指定ブランチをcloneして起動すると、初回に公開モデル・辞書資産・依存関係を取得します。起動後はローカルの http://127.0.0.1:7860 を開いて文章を入力し、生成・再生・WAV保存できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ターミナルで `git clone --branch research/japanese-tts https://github.com/ayutaz/tiny-voca.git`、`cd tiny-voca`、`uv run --locked --extra japanese --group demo python -m tiny_voca.japanese_demo` の順に実行します。初回の資産取得後、表示されたローカルURLをブラウザで開きます。モデル由来の利用条件を確認してから利用してください。

## 変更履歴

- 2026-12-26: 初回登録
