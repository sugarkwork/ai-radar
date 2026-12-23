---
name: "ZONOS3-Small"
genre: "tts-audio"
url: "https://github.com/Zyphra/ZONOS3-Small"
repo: "Zyphra/ZONOS3-Small"
license: "unknown"
stars: 67
language: "Python"
created: "2026-12-22"
updated: "2026-12-23"
forks: 1
open_issues: 1
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 21383
archived: false
flags: ["unverified"]
risk_notes: "投稿のベンチマーク数値、Hugging Face ASR順位、Big Bench Audio結果、レイテンシはREADMEで確認できず、独立検証も未確認。READMEの要件記載はq8で1×H100 80GB（約73GiB VRAM）であり、投稿の「1×80GB GPUで8-bit、58GB weights」という記述とは数値が異なる。README記載の音声対応言語数は機能ごとに異なるため、投稿の35言語評価値を製品対応言語数と混同しないこと。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/petercat721/status/2135687563973186016"]
fetched_at: "2026-12-23T23:36:49.086433+00:00"
---

# ZONOS3-Small

## 出来ること

- 公式READMEによると、ZONOS3-Smallは単一モデルでテキスト音声合成（TTS）、自動音声認識（ASR）、音声理解を扱う。音声認識は100以上の言語、音声翻訳は195言語への対応をREADMEがうたう。音声合成は参照音声によるゼロショット音声複製、声の設計、複数話者生成、ストリーミング出力に対応すると記載。これらはREADMEの機能説明であり、独立した性能検証結果ではない。

## 目的・背景

- 音声合成・音声認識・音声理解を一つのモデルとサーバーで提供する、Zyphraのオープンウェイト音声言語モデル。README記載では総パラメータ数61B、アクティブ3.9BのMoEモデル。

## 依存関係

- README記載の導入方法はuvまたはpipを使用し、PyTorch CUDA 12.8向けインデックスを指定する。サーバー機能と圧縮音声形式には`server` extraを使う。重みは初回実行時にHugging Faceから自動取得される。

## 実行条件

- 公式READMEはLinux x86-64、Python 3.12以上、NVIDIA driver 570以上（CUDA 12.8互換）を要件としている。GPUはq8またはnvfp4でNVIDIA H100 80GBを1基、bf16で2基と記載。q8は約73GiB VRAM、nvfp4は約40GiB VRAMが必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのuvx手順でサーバーを起動する（初回にq8重みを取得）。

```bash
uvx --python 3.12 \
  --index https://download.pytorch.org/whl/cu128 \
  --index-strategy unsafe-best-match \
  --from "zonos3[server] @ git+https://github.com/Zyphra/ZONOS3-Small" \
  zonos3-serve
```

`GET /health`が`{"status":"ok"}`を返すまで待ち、README記載のOpenAI互換APIに音声生成リクエストを送る。APIキーの要否などはこのローカルサーバー手順の記載からは確認できない。

## 変更履歴

- 2026-12-23: 初回登録
