---
name: "HotPE 工具箱构建工具（HotPEBuildTools）"
genre: "other"
url: "https://github.com/VirtualHotBar/HotPEToolBox"
repo: "VirtualHotBar/HotPEToolBox"
license: "MIT"
stars: 2411
language: "Batchfile"
created: "2022-01-02"
updated: "2026-06-24"
forks: 166
open_issues: 44
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 274179
archived: false
flags: ["unverified"]
risk_notes: "公式READMEでは、Windows 10/11イメージが対象で、Windows 11はビルド22000.282以下とされている。利用にはPythonのインストールと、元のシステムイメージの仮想ドライブへのマウントが必要。生成物はHotPEの派生物として扱われ、詳細な条件は公式文書を参照する必要がある。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/bkdgiffug/status/2121882394940571776"]
fetched_at: "2026-12-18T05:16:21.671756+00:00"
---

# HotPE 工具箱构建工具（HotPEBuildTools）

## 出来ること

- 公式READMEは、HotPEの機能としてネットワーク接続、音声、リモート、ダウンロード、HotPEモジュールとEdgelessプラグイン、MTP/RNDIS、Legacy/UEFI、M.2/NVMe、BitLocker解除、ネットワーク共有、USB起動・ローカル起動、ISO生成などを列挙している。これらはREADMEの説明に基づく。

## 目的・背景

- このリポジトリはHotPEの配布版ではなく、HotPEの構築ツール（HotPEBuildTools）を提供する。配布版は公式サイトから入手するようREADMEに案内がある。

## 依存関係

- 公式READMEの手順ではPythonをインストールする。追加の依存パッケージはREADMEに記載されていない。

## 実行条件

- Windows 10/11のシステムイメージが対象。READMEではWindows 11はビルド22000.282以下とされる。元のシステムイメージを仮想ドライブにマウントする必要がある。

対応言語: READMEには利用者が入力・出力に使える自然言語の対応状況は記載されていない。（出典: https://github.com/VirtualHotBar/HotPEToolBox）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをクローンする。
2. Pythonをインストールする。
3. 元のシステムイメージを仮想ドライブにマウントする。
4. `\HotPEBuildTools.PY`を実行し、表示される案内に従う。

## 変更履歴

- 2026-12-18: 初回登録
