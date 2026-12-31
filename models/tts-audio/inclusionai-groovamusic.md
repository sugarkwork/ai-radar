---
name: "GroovaMusic Producer"
genre: "tts-audio"
url: "https://huggingface.co/inclusionAI/GroovaMusic"
model: "inclusionAI/GroovaMusic"
license: "other"
downloads: 0
likes: 52
created: "2026-12-17"
updated: "2026-12-31"
flags: ["unverified"]
risk_notes: "投稿記載の聴取評価値と、序盤・終盤の品質差を報酬に反映した追加学習の詳細は、確認した配布ページとREADMEでは裏付けられません。モデルカードはComposerとエージェント制御部が配布に含まれないと明記しています。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/rS_alonewolf/status/2138594263986315550"]
fetched_at: "2026-12-31T11:57:49Z"
---

# GroovaMusic Producer

## 出来ること

- Producerはスタイルプロンプトと構造化した歌詞を入力として、セクション構造を持つ楽曲を48 kHzステレオ音声として生成する。歌詞には [intro]、[verse]、[chorus]、[bridge]、[outro] などのタグを使える。推論時にABC譜による中間計画を有効化できる。配布されるのはProducerの重みと推論コードで、Composerとエージェント制御部は含まれない。

## 目的・背景

- モデルカードは、長い楽曲の生成とセクション単位の構造化を機能として掲げている。投稿は長い生成で後半の音質や伴奏が劣化する課題への追加学習を説明しているが、この学習方法と効果は確認した公式配布資料では裏付けられない。

## 収録ファイル

- モデルカード記載のチェックポイントは、ルートの config.json、groova/ 以下のProducer重みとトークナイザー、msvae/ 以下のデコーダ設定と重みで構成される。

## 実行条件

- 公式GitHub READMEはCUDA対応NVIDIA GPU、PyTorch 2.9.1、および対応するFlashAttention 2ビルドを指定している。推論依存関係はリポジトリの requirements.txt から導入する手順。公式資料で対応OSは明示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式手順は、GitHubリポジトリを取得して requirements.txt から依存関係を導入し、Hugging Face CLIで inclusionAI/GroovaMusic をローカルへ取得した後、python infer.py --model-dir <モデルディレクトリ> --output-dir outputs/demo を実行する。入力JSONには style_prompt と lyrics を指定する。--cot でABC譜による中間計画を有効にでき、出力例は outputs/demo/song.wav。

## 変更履歴

- 2026-12-31: 初回登録
