---
name: "Irodori-TTS v4.1-Smallで声を設計・固定する手順とWindows実測記録"
genre: "article"
url: "https://x.com/Phantom_202601/status/2122457516441489519"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "性能値・聴取結果・再現性は記事著者の報告で、独立実測ではない。著者自身も固定後の声の揺れの原因を切り分けておらず、seed 2・3は未評価としている。記事に記載された手順の実用性・再現性は未確認（unverified）。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Phantom_202601/status/2122457516441489519"]
fetched_at: "2026-12-22T08:50:35.613413+00:00"
---

# Irodori-TTS v4.1-Smallで声を設計・固定する手順とWindows実測記録

## テーマ

- Irodori-TTS v4.1-SmallのVoice Designで文章から声の特徴を指定し、Speaker Inversionで生成音声から話者埋め込みを学習して声を固定する手順と、Windows環境での実測・トラブル対処を扱う記事。

## 著者の主張

- 著者は、`infer.py` に `--no-ref`、`--caption`、`--seed` を指定し、参照音声なしで音声を生成したと報告。気に入った声のキャプションとseedを使って台詞12本を生成し、`prepare_manifest.py` で潜在を作成後、`train.py --config configs/train_v4_small_speaker_inversion.yaml` で1000ステップ学習。生成時に `--ref-embed` を指定すると埋め込みを利用できるとしている。Windowsで前処理が12本すべてスキップされた際は、FFmpeg 8.1.2 full-shared版のDLLディレクトリを `os.add_dll_directory` で当該プロセスに追加して再実行し、12本を処理できたと報告。著者の環境はWindows 11 Pro、RTX 5060 Ti 16GBを1枚使用、RAM 64GB。生成時間・VRAM値、3役の聴取所見、固定後の声の揺れも著者の報告である。

## 裏取り・注意点

- 本文はIrodori-TTSの具体的なコマンド、学習手順、環境、数値を提示する技術記事。ここに記載した手順と性能値は記事著者の説明・報告であり、独立実測やこの登録での実行確認を意味しない。著者は固定後の声に揺れがあり、固定前後で台詞・キャプション・seedも変えたため原因を切り分けていないと記載。seed 2・3の評価、アクセント調整、Macでの生成は記事中で未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 投稿者本人の記事「生成AI研究室(101) 台詞の声を、誰の声も参照せずに作って固定する——Irodori-TTSのVoice DesignとSpeaker Inversionを16GB機で実測」。記事内に公開日2026-11-17、環境と手順、著者の測定・聴取結果、未確認事項を記載。

## 変更履歴

- 2026-12-22: 初回登録
