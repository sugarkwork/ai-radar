---
name: "Duix Avatar"
genre: "video-gen"
url: "https://github.com/duixcom/Duix-Avatar"
flags: ["unverified"]
risk_notes: "READMEのクライアント配布リンクは別表記の Duix.Avatar リポジトリを指すため、対象版との対応は不明。添付範囲ではライセンスの具体的な条文を確認できない。完全オフライン動作に必要な初期取得物の範囲も不明。 GitHub APIでライセンスを確認できていません。"
repo: "duixcom/Duix-Avatar"
stars: 16914
forks: 2902
open_issues: 428
size_kb: 98909
language: "C"
created: "2024-12-24"
updated: "2026-04-21"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135543159413178590"]
fetched_at: "2026-12-23T11:49:59.050877+00:00"
---

# Duix Avatar

## 出来ること

- READMEによると、人物の外見と声のクローン作成、テキストまたは音声によるアバター動画生成、音声に合わせた口の動きの同期に対応する。作者はオフライン動作と複数モデルの管理を説明している。

## 目的・背景

- 人物動画を基にデジタルアバターを作り、テキストや音声から動画を制作するためのツール。READMEでは音声認識、音声クローン、顔や口の動きの画像処理を技術要素として挙げている。

## 依存関係

- README記載の依存関係はNode.js 18、Docker、guiji2025/fun-asr、guiji2025/fish-speech-ziming、guiji2025/duix.avatarの各イメージ。UbuntuではNVIDIA Container Toolkitも必要とされる。

## 実行条件

- Windows 10 19042.1526以上、またはUbuntu 22.04。NVIDIA GPUと適切なドライバーが必要。推奨構成はi5-13400F、RAM 32GB、RTX 4070。WindowsではDドライブに30GB超、Cドライブ等のイメージ保存先に100GB超の空き容量を要求。Ubuntuでは空き容量100GB超を記載。

対応言語: READMEはスクリプトについて英語、日本語、韓国語、中国語、フランス語、ドイツ語、アラビア語、スペイン語を挙げる。音声認識・合成それぞれの対応範囲は不明。（出典: https://github.com/duixcom/Duix-Avatar）
日本語対応: スクリプトの対応言語に日本語を明記。個別モデルや音声認識・合成の日本語対応条件は不明。（出典: https://github.com/duixcom/Duix-Avatar）

## 最短手順

- Windowsでは `wsl --list --verbose` でWSLを確認し、`wsl --update` を実行してDockerを導入する。Ubuntuでは `docker --version` で確認し、必要ならREADMEの手順でDocker、NVIDIAドライバー、Container Toolkitを導入する。ドライバーは `nvidia-smi` で確認。リポジトリの `deploy` ディレクトリで `docker-compose up -d` を実行する。軽量版は `docker-compose -f docker-compose-lite.yml up -d`。READMEでは通常版は3サービス、軽量版は `Duix.Avatar-gen-video` の1サービスを確認するよう案内している。

## 変更履歴

- 2026-12-23: 初回登録
