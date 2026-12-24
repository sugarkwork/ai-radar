---
name: "Cursor shaders for Ghostty and Kitty"
genre: "other"
url: "https://github.com/sahaj-b/cursor-shaders"
repo: "sahaj-b/cursor-shaders"
license: "MIT"
stars: 1254
language: "GLSL"
created: "2025-10-27"
updated: "2026-10-03"
forks: 20
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 23
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/awe0_io/status/2135597067469025577"]
fetched_at: "2026-12-24T05:50:37.264067+00:00"
---

# Cursor shaders for Ghostty and Kitty

## 出来ること

- Ghostty向けにカーソルのワープ風軌跡、スイープ軌跡、テール軌跡、円形・矩形の波紋やブーム効果を提供する。Kitty向けの移植は軌跡効果のみ。各シェーダーには色、継続時間、サイズ、太さなどの調整値やイージング関数があり、コード内の値を変更してカスタマイズできる。効果や互換条件はREADMEの説明に基づく。

## 目的・背景

- READMEでは、Neovideのカーソルアニメーションなどに着想を得たとしている。カーソル移動やカーソル形状の切り替えに視覚効果を加えるシェーダー集。

## 依存関係

- GhosttyではGhosttyのカスタムシェーダー機能を使う。KittyではREADME記載のKitty 0.49以上が必要で、Kitty向けは軌跡効果に限られる。

## 実行条件

- GhosttyはリポジトリをGhosttyのシェーダーディレクトリに配置し、設定ファイルに使用するシェーダーのパスを追加する。Kittyはkittyフォルダー内のファイルを設定ディレクトリにコピーし、kitty.confでcursor_trailとcustom_shadersを設定する。READMEではKittyのシェーダーAPI 0.49.2は軌跡が非アクティブな間カーソルを公開しないため、形状変更だけで起動する効果はKitty向けにできないと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Ghosttyではリポジトリを`~/.config/ghostty/shaders`へ配置し、`~/.config/ghostty/config`に`custom-shader = shaders/ghostty/使用するファイル.glsl`を追加する。Kittyでは`kitty/`の内容を`~/.config/kitty/shaders/`へコピーし、`kitty.conf`に`cursor_trail 1`と`custom_shaders cursor-warp`（またはcursor-sweep、cursor-tailのいずれか）を設定する。READMEの例では軌跡シェーダーを1つ選ぶ。

## 変更履歴

- 2026-12-24: 初回登録
