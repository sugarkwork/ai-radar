---
name: "Dexter-1"
genre: "mcp-server"
url: "https://github.com/Steelman-Labs/dexter"
repo: "Steelman-Labs/dexter"
license: "Apache-2.0"
stars: 334
language: "Python"
created: "2026-12-10"
updated: "2026-12-23"
forks: 38
open_issues: 16
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1109
archived: false
flags: ["unverified"]
risk_notes: "READMEが説明する機能・性能は作者側の記述で、独立した実機検証は未確認です。README自身もApple siliconのMLX経路について、往復遅延が700ms以上で一部ジェスチャーが失敗し得る、全体的な品質は高くないと説明しています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2133035660579631450"]
fetched_at: "2026-12-26T06:07:15.294814+00:00"
---

# Dexter-1

## 出来ること

- READMEによると、Dexter-1はGUI上でカーソル移動、クリック、ダブルクリック、ドラッグ＆ドロップ、スクロールを行う0.8Bのvision-language-actionモデルです。画面フレームとマウス状態を送るクライアント、および予測を返すサーバーを使います。MCP経由での利用に加え、dexter-clientを使って独自のエージェントループから操作する方法も記載されています。

## 目的・背景

- 画面を見てGUI操作を実行するモデルと、操作を送るクライアント、推論を返すサーバーを組み合わせて利用する構成です。READMEは、独自のエージェントループではプランナーがスクリーンショットを読み、操作手順を決め、Dexterが実画面で実行する流れを説明しています。

## 依存関係

- 導入方法と実行環境により異なります。README記載のランチャーでは、macOSはuv経由でプラグインを導入し、WindowsはPowerShellのほか、ランチャーが固定版uv・Python 3.13・リリースwheelを取得します。Linuxはcurlまたはwget、sha256sum、tarを必要とし、wheelの要件はglibc 2.39以上、x86_64またはaarch64です。LinuxのWayland利用にはxdg-desktop-portalのRemoteDesktop・ScreenCastポータルとPipeWireが必要です。

## 実行条件

- READMEにはmacOS・Windows・Linux向けのプラグイン導入手順があります。Windowsはx64対応で、Windows on ARMは非対応と記載されています。LinuxはX11またはWaylandに対応し、Waylandでは画面共有時に「Allow Remote Interaction」を許可する手順があります。サーバーはApple silicon MacでMLX、NVIDIA GPU環境でPyTorch/CUDAを使う手順が例示されています。具体的なコマンドと環境条件はREADMEを参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeの場合は `claude plugin marketplace add Steelman-Labs/dexter` の後に `claude plugin install dexter@dexter` を実行し、Windowsでは `dexter-windows@dexter` を指定して再起動します。Codex向けコマンドもREADMEに記載されています。独自のサーバー起動では、リポジトリの `src/server` で `uv sync` を実行し、環境に応じて `uv run dexter-server serve --host 127.0.0.1 --port 8765 --device mlx` またはCUDA用コマンドを実行します。

## 変更履歴

- 2026-12-26: 初回登録
