---
name: "HeartMuLa / heartlib"
genre: "tts-audio"
url: "https://github.com/HeartMuLa/heartlib"
repo: "HeartMuLa/heartlib"
license: "Apache-2.0"
stars: 3900
language: "Python"
created: "2026-01-15"
updated: "2026-12-08"
forks: 496
open_issues: 100
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 13
size_kb: 10472
archived: false
flags: ["unverified"]
risk_notes: "READMEでは多言語対応を「ほぼすべての言語」と説明しているが、対応言語の具体的な一覧や日本語の明示はない。最新内部版HeartMuLa-7Bの性能比較は作者の主張であり、公開版の独立評価を示すものではない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2137790971702079606"]
fetched_at: "2027-01-01T12:04:26.005842+00:00"
---

# HeartMuLa / heartlib

## 出来ること

- READMEによると、HeartMuLaは歌詞とスタイルタグを条件にボーカル入り楽曲を生成するモデル群。関連モデルとして、音楽コーデックHeartCodec、歌詞書き起こし向けHeartTranscriptor、音楽説明と音声の整合・検索向けHeartCLAPも紹介されている。ローカル実行用コードと重みが公開され、HeartMuLaのオンライン利用も案内されている。

## 目的・背景

- 楽曲生成、音声のトークン化・再構成、歌詞書き起こし、音楽テキスト検索に使うモデル群と推論コードを公開している。

## 依存関係

- READMEには具体的な依存パッケージ一覧の記載がない。ローカル導入手順ではリポジトリをcloneして `pip install -e .` を実行する。

## 実行条件

- READMEはローカル導入にPython 3.10を推奨している。推論に必要なGPUやVRAMの具体的な最低条件は記載されていない。

対応言語: HeartMuLaの楽曲生成はREADMEで「ほぼすべての言語」を対象とする多言語対応と説明されているが、具体的な言語一覧はない。（出典: https://github.com/HeartMuLa/heartlib）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし `cd heartlib`、`pip install -e .` を実行。その後、Hugging FaceまたはModelScopeからチェックポイントを取得する。READMEには `hf download --local-dir './ckpt' 'HeartMuLa/HeartMuLaGen'` などの取得例が載っている。

## 変更履歴

- 2027-01-01: 初回登録
