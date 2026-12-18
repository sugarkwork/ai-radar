---
name: "Tontaube"
genre: "tts-audio"
url: "https://github.com/craitech/tontaube"
repo: "craitech/tontaube"
license: "Apache-2.0"
stars: 44
language: "C++"
created: "2026-08-26"
updated: "2026-12-09"
forks: 6
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 16
size_kb: 32907
archived: false
flags: ["unverified"]
risk_notes: "READMEのQuick startにあるAPI URLは取得資料で伏せられており、リクエスト例をそのまま実行するためのURLは確認できない。性能値はREADME記載の作者側の報告で、独立実測ではない。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/ai_hakase_/status/2121907822761750795"]
fetched_at: "2026-12-18T15:14:01.673078+00:00"
---

# Tontaube

## 出来ること

- READMEでは、Tontaube V1.1を音声合成モデルとして説明し、音声クローニング、長文音声生成、低遅延ストリーミングに対応するとしています。推論サーバーを提供し、4-bitモデルとフル精度モデルを別途配布しています。性能値はREADMEに記載された作者側の報告です。

## 目的・背景

- READMEによると、Tontaube V1.1は英語・ドイツ語を中心に複数言語の音声合成を行うモデルで、このリポジトリには推論サーバーが含まれます。モデル重みは別のHugging Faceリポジトリから初回起動時に取得されます。

## 依存関係

- Quick startの記載では、Linux、Python 3.12、NVIDIA GPU（Ampere世代以降）またはx86-64 CPU、FFmpeg、Opus runtimeが必要です。チェックアウトから起動する場合はuvも必要です。READMEはPyPIインストールでは依存関係が新たに解決され、チェックアウトとuv.lockの組み合わせがテスト済み環境だと説明しています。

## 実行条件

- README記載のQuick startでは、Linux上でPython 3.12とNVIDIA GPU（Ampere世代以降）またはx86-64 CPUを使います。初回起動時に有効なモデルをローカルキャッシュへダウンロードします。4-bitモデルは小型NVIDIA GPUまたはCPU、フル精度モデル用のvLLMバックエンドは大型GPU向けとして説明されています。

対応言語: Tontaube V1.1およびTurboは英語、ドイツ語、スペイン語、フランス語、イタリア語、オランダ語、ポルトガル語。Flashは英語。（出典: https://github.com/craitech/tontaube）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`pip install tontaube`（または `uv tool install --python 3.12 tontaube`）でインストールし、`tontaube serve`でサーバーを起動する方法です。モデル読み込み後にAPIを利用し、READMEのcurl例ではテキスト、言語、音声タグ、出力形式を指定してWAVを生成します。取得したREADMEではAPI URLが伏せられているため、実行可能な完全なリクエスト先は確認できません。

## 変更履歴

- 2026-12-18: 初回登録
