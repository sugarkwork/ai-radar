---
name: "CADIO"
genre: "other"
url: "https://github.com/thinksmart-systems/cadio"
repo: "thinksmart-systems/cadio"
license: "Apache-2.0"
stars: 43
language: "Rust"
created: "2026-12-09"
updated: "2026-12-28"
forks: 0
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 76182
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・検証範囲の記述は作者による説明で、独立した実機評価ではない。デスクトップ配布はmacOS Apple SiliconまたはLinux x86_64（GTK 4.14以上）。ソースビルドにはRust Edition 2024対応ツールチェーン、rustfmt、clippy、just、OpenSpecが必要とされる。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/hsianghui/status/2137194315474718736"]
fetched_at: "2026-12-28T03:31:37.118015+00:00"
---

# CADIO

## 出来ること

- CADIOはRust製の3D CADシステム。READMEは、B-Rep/NURBSジオメトリ、ブーリアン演算、ブレンド、スイープ、ロフト、STEPのインポート・エクスポート、STL・3MF等のメッシュ形式、投影図面生成を機能として挙げている。Rust DSLと設計ドキュメント表現、デスクトップアプリ、ヘッドレスCLI、Unix socket、MCPブリッジを備えると説明している。これらの機能範囲はREADMEに基づく作者の説明。

## 目的・背景

- 設計をRustコードで表現し、パラメータ変更をルール化して再構築・テストできるようにすることを掲げる。READMEの例では、モーターパイロット径とクリアランスから穴径を計算するRustコードを示し、16、22、30 mmのパイロット径で公称クリアランスと期待体積を検査するフィットテストを紹介している。例と検証内容はREADME上の説明。

## 依存関係

- ソースビルドではRust Edition 2024対応ツールチェーン、rustfmt、clippy、just、OpenSpecが必要とREADMEに記載。初回はCargo.lockに対してcrates.ioからcrateを取得し、その後のjustゲートはオフラインで実行すると説明している。ネイティブインストーラーとアップデーターにはPythonランタイム不要との記載がある。

## 実行条件

- デスクトップ版の配布対象はmacOS（Apple Silicon）またはLinux（x86_64、GTK 4.14以上）。CLIで.cadioファイルをヘッドレス実行する例がREADMEにある。ソースからのビルドにはRust Edition 2024対応ツールチェーン等が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順では、macOS Apple SiliconまたはLinux x86_64でインストーラーを実行してbeta版を導入し、`~/.local/bin`をPATHに追加する。ソースから試す場合は、初回に`cargo fetch --locked`を実行し、例として`cargo run -q -p cadio-app --offline --locked -- run examples/gallery/l_bracket.cadio`でギャラリーファイルをヘッドレス実行する。

## 変更履歴

- 2026-12-28: 初回登録
