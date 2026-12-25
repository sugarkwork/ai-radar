---
name: "LuaCAD"
genre: "3d-motion"
url: "https://github.com/ad-si/LuaCAD"
flags: ["unverified"]
risk_notes: "READMEはスクリプトがサンドボックス化されていないと明記している。MCPのinfo、render、convertを無承認で許可すると、実行ユーザーの権限でプログラム実行やファイル変更が可能。実機動作は未確認。"
repo: "ad-si/LuaCAD"
stars: 159
forks: 12
open_issues: 5
size_kb: 83193
language: "Rust"
created: "2025-03-02"
updated: "2026-12-16"
archived: false
license: "AGPL-3.0"
commits_30d: 12
commits_90d: 21
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123461312428794210"]
fetched_at: "2026-12-25T04:17:21.591000+00:00"
---

# LuaCAD

## 出来ること

- Lua 5.4で2D・3Dモデルを記述し、3MF、STL、OBJ、PLY、OFF、AMF、SVG、SCADへ出力できる。PNGレンダリング、既存の.scadの読み込みにも対応するとREADMEは説明する。StudioはGPUでCSGツリーを描画し、メッシュ構築を待たずにブーリアン結果を表示する。MCPではinfo、render、convert、lint、api_docsを提供する。

## 目的・背景

- RustエンジンにLuaを組み込み、ManifoldでCSGを評価するCADツール。OpenSCADを別途インストールせずに.scadを評価できるとされる。ブラウザー版はWebAssemblyを使い、READMEによればモデルをアップロードせずに実行する。

## 依存関係

- ソースからのビルドにはRust、C++コンパイラー、CMakeが必要。C/C++依存関係は同梱されるとREADMEに記載。エディター補完にはlua-language-serverを使用する。OpenSCAD経由の出力を選ぶ場合はOpenSCAD実行ファイルが必要。

## 実行条件

- Studioの描画にはmacOSでMetal、WindowsでVulkanまたはDirectX 12、LinuxでVulkanが必要。Linuxではウィンドウシステムのライブラリも実行時に読み込む。ブラウザーの3DプレビューにはWebGPUが必要で、利用できない場合もスクリプト実行と出力は可能とされる。MCPは標準入出力を使用し、モデル実行は既定で2分を超えると停止する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Homebrewで `brew install ad-si/tap/luacad` を実行する。Cargoの場合は `cargo install luacad` と `cargo install luacad-studio` を使用する。既存のmodel.luaを `luacad convert model.lua output.3mf` で変換し、`luacad render model.lua preview.png` で画像出力する。Studioは `luacad-studio model.lua` で開く。MCP接続はREADMEの例では `claude mcp add luacad -- luacad mcp`。信頼できるスクリプトのみ実行する。

## 変更履歴

- 2026-12-25: 初回登録
