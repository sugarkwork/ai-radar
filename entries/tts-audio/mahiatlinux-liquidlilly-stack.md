---
name: "LiquidLilly-stack"
genre: "tts-audio"
url: "https://github.com/mahiatlinux/LiquidLilly-stack"
flags: ["unverified"]
risk_notes: "実験段階。短い挨拶の聞き逃し、質問の繰り返し、語尾の欠落が起こり得る。自然言語の対応範囲と日本語対応はREADMEでは不明。モデルの利用条件は別途確認が必要。"
repo: "mahiatlinux/LiquidLilly-stack"
stars: 24
forks: 2
open_issues: 0
size_kb: 153
language: "Python"
created: "2026-12-19"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/mapte_fireball/status/2134644742927622309"]
fetched_at: "2026-12-20T21:48:17.712147+00:00"
---

# LiquidLilly-stack

## 出来ること

- ローカルのブラウザーで音声通話を行う。作者によれば、応答中の割り込みや同時発話に対応する。INT8版と通常版を選択できる。録音は保存せず、同時通話は1件。セットアップ後はオフライン実行できると説明されている。

## 目的・背景

- LFM3-Audio-2Bがマイク音声と再生済み音声を80msごとに処理し、Caramel-2が生成途中の応答を音声化する。独立した文字起こしサービスは使用しない。学習コードは未公開。

## 依存関係

- uv、Python 3.13、モデル重み・トークナイザー・設定・上流モデルコードが必要。macOSではMLX、LinuxではCUDAを使用する。音声ワークレットのテストにはNode.jsが必要。

## 実行条件

- macOS 15以降のApple Siliconとネイティブarm64 Python、またはLinux x86-64のbfloat16対応NVIDIA GPUとCUDA 13互換ドライバー。Intel MacとRosettaは非対応。作者のRTX 5060 Tiでのウォームアップ後のサーバーVRAMは通常版6.9 GiB、INT8版5.2 GiB。MacではINT8推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvとPython 3.13を用意し、git clone https://github.com/mahiatlinux/LiquidLilly-stack.git で取得する。cd LiquidLilly-stack の後、uv sync --frozen --no-dev を実行する。INT8版は .venv/bin/python -m liquidlilly.fetch --quantize int8、続いて .venv/bin/python -m liquidlilly --quantize int8 を実行する。通常版は両コマンドから --quantize int8 を外す。サーバーURLが表示されたら同じPCのブラウザーで開き、Start callを選んでマイクを許可する。終了はEnd call、GPU解放はCtrl+C。

## 変更履歴

- 2026-12-20: 初回登録
