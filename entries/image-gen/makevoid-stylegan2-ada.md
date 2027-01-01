---
name: "makevoid/stylegan2-ada"
genre: "image-gen"
url: "https://github.com/makevoid/stylegan2-ada"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載がなく、ライセンスは確認できません。Dockerイメージの公開にはDocker Hub等のレジストリアカウントでログインする必要があるとREADMEに記載されています。記載手順の実用性・再現性は独立検証されていません。 GitHub APIでライセンスを確認できていません。"
repo: "makevoid/stylegan2-ada"
stars: 0
forks: 1
open_issues: 0
size_kb: 1416
language: "Python"
created: "2021-08-23"
updated: "2021-10-21"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ai_hakase_/status/2138775215609917613"]
fetched_at: "2027-01-01T19:54:32.832455+00:00"
---

# makevoid/stylegan2-ada

## 出来ること

- StyleGAN2-ADAのTensorFlow実装をDockerイメージとしてビルドし、レジストリへ公開するためのフォークです。READMEはDockerfileの更新とdocker-compose.ymlの追加を挙げています。

## 目的・背景

- READMEによると、このフォークではDocker構成を更新し、docker-compose.ymlでイメージをビルド・公開できるようにしています。

## 依存関係

- READMEの元実装要件には、64-bit Python 3.6または3.7、TensorFlow 1.14（Linuxでは1.15も対応、TensorFlow 2.xは非対応）、CUDA 10.0、cuDNN 7.5、およびNVIDIA GPU環境が挙げられています。フォークのREADMEは、必要なライブラリ依存を含むイメージを提供Dockerfileからビルドするよう案内しています。

## 実行条件

- READMEはLinuxとWindowsをサポート対象とし、性能・互換性の理由からLinuxを推奨しています。元実装の要件として、NVIDIAドライバーと12 GB以上のGPUメモリを持つ高性能NVIDIA GPU 1〜8基を挙げています。Dockerレジストリへ公開する場合は、Docker Hub等のアカウントでログインが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. docker-compose.ymlのユーザー名とリポジトリ名を編集します。2. 必要ならtraining/training_loop.pyなどの設定を調整します。3. `docker-compose build`でイメージをビルドします。4. `docker-compose push`でレジストリへ公開します。実行時は公開したイメージ名をnvidia-dockerで指定するようREADMEに記載されています。

## 変更履歴

- 2027-01-01: 初回登録
