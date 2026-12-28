---
name: "Patina"
genre: "3d-motion"
url: "https://github.com/Kim2091/patina-toolset"
repo: "Kim2091/patina-toolset"
license: "Apache-2.0"
stars: 121
language: "Python"
created: "2026-12-25"
updated: "2026-12-27"
forks: 12
open_issues: 0
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 62940
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・性能に関する説明は作者による記述で、独立した実機検証は未確認。Windowsでは圧縮DDS用ツールの別途ビルドが必要。小道具のアトラス付き生成はLinuxのみで、macOSは非対応。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/CY160909/status/2137212058898690438"]
fetched_at: "2026-12-28T00:27:34.491503+00:00"
---

# Patina

## 出来ること

- LLMが短く読みやすい手続き型レシピを作成し、アーティストがレシピを直接編集したり、エージェントと同じファイルを共同編集したりできる。READMEには、シームレスなPBRテクスチャの制作とPNG・DDS・glTF・Substance Designer形式などへの書き出し、既存テクスチャを参考にしたレシピ作成、ブラウザ上のライブプレビュー・スライダー・バージョン履歴、Pythonファイルでのメッシュ制作が記載されている。作者は最大8Kのテクスチャ、Vulkan GPU上での512pxプレビューや4K素材のレンダリング速度も説明しているが、これらは作者の記述で独立検証されていない。

## 目的・背景

- 作者は、画像を直接生成するのではなく編集可能な手続きレシピで素材を作り、アーティストが制作を制御・引き継げるツールとして開発したと説明している。

## 依存関係

- README記載の導入手順ではuvとVulkanドライバーを用意し、リポジトリを取得して `uv sync --extra mcp` を実行する。GPUがない場合もLinuxのMesa lavapipeなどを使ったCPU実行が可能だが、遅くなると説明されている。

## 実行条件

- READMEではLinuxとWindowsに対応し、macOSはVulkanのみを使うため非対応としている。テクスチャと詳細メッシュは両OSで利用可能。圧縮DDSはLinuxで `bash scripts/fetch_toolchain.sh bc7enc` を一度実行し、Windowsではbc7enc_rdoをビルドして `bc7enc.exe` をPATHに置く必要がある。アトラスを焼き込んだ小道具はLinuxのみで、Blenderを取得する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリをcloneして `cd patina-toolset`、`uv sync --extra mcp` を実行後、`uv run patina sheet presets/old_brick_wall.pat -o brick.png` で同梱レシピをレンダリングする。GUIは `uv run patina gui` で起動する。

## 変更履歴

- 2026-12-28: 初回登録
