---
name: "Chatterbox"
genre: "tts-audio"
url: "https://huggingface.co/ResembleAI/chatterbox"
model: "ResembleAI/chatterbox"
license: "mit"
downloads: 4564927
likes: 1992
created: "2025-04-24"
updated: "2026-06-10"
flags: ["unverified"]
risk_notes: "投稿者による一括導入・動作報告は独立検証ではない。モデル単独のVRAM使用量や速度は公式資料で確認できない。公式READMEは2026年8月時点で研究終了・保守終了と記載。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2132085758005809258"]
fetched_at: "2026-12-27T01:09:43Z"
---

# Chatterbox

## 出来ること

- テキストから音声を生成する英語向けTTSモデル。公式モデルページには音声プロンプトを指定した生成例もある。多言語版は別モデルで、公式READMEにMultilingual V3の対応言語が記載されている。

## 目的・背景

- 作者はChatterboxをオープンソースの音声合成モデル群として公開。公式READMEは2026年8月時点で研究終了・保守終了とし、MITライセンスのアーカイブとして公開を継続すると説明している。

## 収録ファイル

- Hugging FaceのモデルリポジトリにはREADME、モデル重み、トークナイザー等が含まれる。モデルカード上のリポジトリ容量は13.9 GB。

## 実行条件

- 作者のREADMEではPython 3.11、Debian 11で開発・テストし、依存関係はpyproject.tomlに固定したと記載。導入例はpip install chatterbox-tts。GPU、VRAM、OS別の最低要件は公式資料で確認できない。

対応言語: 基本モデルChatterboxは英語。別モデルのChatterbox Multilingual V3は、公式README記載でアラビア語、デンマーク語、ドイツ語、ギリシャ語、英語、スペイン語、フィンランド語、フランス語、ヘブライ語、ヒンディー語、イタリア語、日本語、韓国語、マレー語、オランダ語、ノルウェー語、ポーランド語、ポルトガル語、ロシア語、スウェーデン語、スワヒリ語、トルコ語、中国語に対応。（出典: https://github.com/resemble-ai/chatterbox）
日本語対応: 基本Chatterboxは英語版。別モデルのChatterbox Multilingual V3は日本語に対応すると公式READMEに明記。（出典: https://github.com/resemble-ai/chatterbox）

## 使い方

- 公式例ではchatterbox-ttsを導入し、ChatterboxTTS.from_pretrained(device="cuda")でモデルを読み込み、model.generate(text)で生成してtorchaudio.saveでWAV保存する。別の声を使う例ではaudio_prompt_pathを指定する。

## 変更履歴

- 2026-12-27: 初回登録
