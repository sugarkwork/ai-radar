---
name: "Natron"
genre: "video-gen"
url: "https://github.com/NatronGitHub/Natron"
repo: "NatronGitHub/Natron"
license: "GPL-2.0"
stars: 5829
language: "C++"
created: "2018-01-10"
updated: "2026-12-12"
forks: 470
open_issues: 287
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 179010
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/0xclayo/status/2121219222617399615"]
fetched_at: "2026-12-12T09:49:46.631542+00:00"
---

# Natron

## 出来ること

- 公式READMEは、NatronをAdobe After Effects、Foundry Nuke、Blackmagic Fusionに類する無料のオープンソース動画コンポジターと説明している。32-bit浮動小数点のリニアカラー処理、OpenColorIOによる色管理、OpenImageIOとFFmpeg経由の各種動画・画像形式、OpenFXプラグイン対応を挙げる。また、ロトスコープ、ロトペイント、トラッキング、キーフレーム編集、マルチチャンネル合成、Pythonスクリプト連携、GUIなしのコマンドライン描画に対応すると記載している。

## 目的・背景

- 動画・画像の合成と視覚効果制作に使うデスクトップソフトウェア。投稿者は自身の制作ツール紹介の中でNatronを「compositing lab」と呼んでいる。

## 依存関係

- 公式READMEは、OpenColorIO、OpenImageIO、FFmpegを機能説明に挙げ、バイナリ配布物にはOpenFX-IO、OpenFX-Misc、OpenFX-Arena、OpenFX-G'MICのプラグインセットが含まれると記載している。

## 実行条件

- 公式README記載のNatron 2.6バイナリは64-bitのみ。Windows 10以降（x86-64）またはWindows 11 on Arm（ARM64、preview）、macOS 14以降（Apple SiliconまたはIntel）、Linux（x86-64またはaarch64、glibc 2.34以降）に対応する。ビューアにはOpenGL 2.0と指定拡張が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEによると、GitHub ReleasesまたはNatron公式サイトからOSに合うバイナリを入手する。LinuxではFlatpakを使う場合、`flatpak install fr.natron.Natron` を実行する。投稿にある7ツールを連携させる具体的手順は、提示された投稿本文とREADMEの範囲では確認できない。

## 変更履歴

- 2026-12-12: 初回登録
