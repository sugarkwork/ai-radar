---
name: "ACE Music V1 Flash"
genre: "tts-audio"
url: "https://huggingface.co/ACE-Music/ACE-Music-V1-Flash"
model: "ACE-Music/ACE-Music-V1-Flash"
license: "other"
downloads: 5367
likes: 756
created: "2026-12-11"
updated: "2026-12-12"
flags: ["unverified"]
risk_notes: "モデルカードとREADMEの説明・ベンチマーク値は作者側の記述で、独立した実機検証は行っていない。重みのライセンスはApache-2.0ではなくACE Music v1 Flash Community License Agreement。商用利用は条件付きで、年間売上50万米ドル超では通知と別途ライセンスが必要となる場合があり、音楽生成を主目的とするサービスの提供には売上にかかわらず別途書面ライセンスが必要。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/acemusicAI/status/2131437607804391816"]
fetched_at: "2026-12-15T07:06:08Z"
---

# ACE Music V1 Flash

## 出来ること

- 説明文と任意の歌詞から、最大10分・48 kHzステレオの楽曲を生成するモデルとして紹介されている。歌唱またはインストゥルメンタルに対応し、ABC記譜による旋律・コードの作成や、既存曲のカバー機能もREADMEに記載。

## 目的・背景

- モデルカードは、ACE Music v1 Flashをローカル推論向けに訓練した版と説明し、Qwen3.5 2Bをループ型Transformerに改変した構成と記載。投稿者は「世界最高」「SOTA級」と称し、8 GB VRAM、RTX 5090で最初の音まで4.4秒、全曲24秒と主張している。モデルカードではRTX 5090で最初の音まで4.4秒と説明する一方、3分40秒の曲の完了時間は55秒と記載。これらは投稿者・作者側の主張で、実測値として独立確認していない。

## 収録ファイル

- Hugging Faceモデルリポジトリは重みを収録する。モデルカードでは、言語モデルや音声生成用モデル等の構成フォルダを、利用設定に応じてダウンロードする方法を案内している。実行プログラムは別の公式GitHubリポジトリにある。

## 実行条件

- 公式READMEはApple silicon、NVIDIA、AMD、Vulkan、CPUの各環境と、8 GB GPUメモリからの実行を案内している。導入ガイドではモデル用ディスク容量を約13 GBとしている。対応環境や必要な設定はGPU・バックエンドによって異なる。

対応言語: 作者は歌唱出力について30言語対応と記載。モデルカード内で個々の対応言語一覧は確認できず。（出典: https://huggingface.co/ACE-Music/ACE-Music-V1-Flash）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの手順では、Hugging Face CLIで必要なモデルファイルをダウンロードし、`acemusic service start --models ./models` でサービスを開始する。公式READMEにはアプリのインストール後、`acemusic run "your description of the song" --lyrics-file lyrics.txt -o song.flac` のように説明文と歌詞ファイルを指定して生成する例もある。

## 変更履歴

- 2026-12-15: 初回登録
