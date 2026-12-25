---
name: "Audiobook Creator"
genre: "tts-audio"
url: "https://github.com/prakharsr/audiobook-creator"
repo: "prakharsr/audiobook-creator"
stars: 565
forks: 56
open_issues: 9
size_kb: 87474
language: "Python"
created: "2025-02-11"
updated: "2026-12-18"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/CY160909/status/2133510163478855940"]
fetched_at: "2026-12-25T05:04:24.414257+00:00"
---

# Audiobook Creator

## 出来ること

- EPUB・PDF・TXTなどの書籍を音声化する。LLMで登場人物の属性を推定し、各行に話者を割り当てる。Qwen3-TTSでは音声設計指示やキャラクター別の参照音声を利用できる。Kokoro TTS、Orpheus-TTSにも対応。M4Bの表紙・メタデータ・章情報や、MP3、WAVなどの出力をREADMEが説明している。

## 目的・背景

- 小説の地の文と台詞を区別し、登場人物ごとの音声を長編でも再利用するための制作工程を提供する。Qwen3-TTSでは固定の参考文を読み上げたWAVを生成し、その後の音声生成でBaseモデルによるクローンに使用する。音声の一貫性や品質の改善幅は独立に測定していない。

## 依存関係

- 話者識別と属性推定にはOpenAI互換API経由のLLMを使用する。音声エンジンはQwen3-TTS、Kokoro、Orpheusから選択する。Qwen3-TTSはvllm-omniのHTTPサーバーを使用し、UIにはGradioを使用する。感情タグ追加はOrpheus専用の任意工程。

## 実行条件

- Pythonプロジェクト。Dockerのビルドまたは既存イメージの利用をREADMEが案内している。Qwen3-TTSの参照音声生成にはVoiceDesign HTTPサーバーが必要。必要なGPU・VRAM・OSの具体的条件は添付READMEの取得範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. book_to_txt.pyで書籍を変換し、converted_book.txtを得る。
2. identify_characters_and_output_book_to_jsonl.pyで人物情報と行ごとの話者を生成する。
3. Qwen3-TTSで音声を設計する場合はgenerate_voice_designs.pyを使用する。
4. 参照音声を使う場合は./scripts/serve_qwen3_tts.sh voicedesignでサーバーを起動し、generate_reference_clips.pyでWAVと対応表を生成する。
5. generate_audiobook.pyで音声を生成する。参照音声生成済みの場合はQwen3-TTS Baseによるクローンへ自動切替する。

## 変更履歴

- 2026-12-25: 初回登録
