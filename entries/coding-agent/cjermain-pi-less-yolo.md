---
name: "pi-less-yolo"
genre: "coding-agent"
url: "https://github.com/cjermain/pi-less-yolo"
repo: "cjermain/pi-less-yolo"
license: "Apache-2.0"
stars: 177
language: "Shell"
created: "2026-03-21"
updated: "2026-12-26"
forks: 26
open_issues: 15
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 909
archived: false
flags: ["unverified"]
risk_notes: "README はこの構成をセキュリティ保証とはしておらず、コンテナ脱出の可能性とマウント先への完全な書き込み権限を明記しています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131645360736977000"]
fetched_at: "2026-12-27T13:21:20.613112+00:00"
---

# pi-less-yolo

## 出来ること

- Pi coding agent を Chainguard ベースのコンテナ内で起動する mise shim です。README には通常実行、read-only 実行、ACP 接続、コンテナイメージのビルド、シェル起動、更新、ヘルスチェック用の mise task が記載されています。

## 目的・背景

- 作者は、AI coding agent による誤操作などの影響範囲を抑える目的で、作業ディレクトリを中心にコンテナ実行を構成しています。README は「less YOLO, not no YOLO」と説明し、コンテナ脱出の可能性と、マウントしたディレクトリが完全に書き込み可能である点を明記しています。

## 依存関係

- README の前提条件は mise 2024.12.0 以降、Docker（macOS では Desktop、Linux では Engine）または Podman、git です。Podman では `PI_CONTAINER_RUNTIME=podman`、`podman-docker` パッケージ、または symlink を使う方法が記載されています。

## 実行条件

- README 記載の手順ではリポジトリを clone して `mise run install` を実行し、続けて `mise run pi:build` でイメージをビルドします。その後、任意のプロジェクトディレクトリで `mise run pi` を実行します。作業ディレクトリと `~/.pi/agent` がマウントされ、資格情報は環境変数または `~/.pi/agent/auth.json` から利用できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```bash
git clone https://github.com/cjermain/pi-less-yolo.git
cd pi-less-yolo
mise run install
mise run pi:build
cd ~/my-project
mise run pi
```
read-only 実行は `mise run pi:readonly` です。

## 変更履歴

- 2026-12-27: 初回登録
