---
name: "ZONOS3-Mini GGUF 既定音声の設定と話者ID一覧"
genre: "tts-audio"
url: "https://huggingface.co/Zyphra/ZONOS3-Mini/blob/main/gguf/voices/README.md"
published: "2026-11-30"
flags: ["unverified"]
risk_notes: "unverified。README記載の設定手順と既定音声の動作は実用・再現性を独立確認していない。"
type: "article"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/ai_hakase_/status/2120820658787541072"]
fetched_at: "2026-12-06T17:14:59.117211+00:00"
---

# ZONOS3-Mini GGUF 既定音声の設定と話者ID一覧

## テーマ

- ZONOS3-MiniのGGUFサーバーで既定音声を利用するためのフォルダ指定と話者IDの一覧。

## 著者の主張

- READMEは、各音声クリップに参照コード（`.codes.npy`、int32 `[frames, 10]`）と話者埋め込み（`.embedding.npy`、float32 `[192]`）が含まれ、サーバーはエンコーダーを介さず利用できると説明している。設定では音声フォルダを`--tts-default-voices-dir`に渡す。列挙されたIDは`GET /v2/speakers`で使用するものとされる。

## 裏取り・注意点

- 上記の設定方法、配列形式、話者IDは公式Hugging Faceリポジトリ内の対象READMEで確認した記載。実際のサーバーでの動作や再現性は独立検証していない。これは既定音声の設定・一覧を扱うREADMEであり、43言語すべての音声IDを網羅する一覧ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Zyphra/ZONOS3-Mini gguf/voices/README.md](https://huggingface.co/Zyphra/ZONOS3-Mini/blob/main/gguf/voices/README.md)

## 変更履歴

- 2026-12-06: 初回登録
