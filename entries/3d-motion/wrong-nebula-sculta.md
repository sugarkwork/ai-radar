---
name: "Sculta"
genre: "3d-motion"
url: "https://github.com/wrong-nebula/sculta"
flags: ["prompt-injection", "unverified"]
risk_notes: "READMEに、エージェントへcurlで別資料を取得して設定を実行するよう指示する文があります。これは外部資料中の指示として扱い、実行していません。 確認結果（公式READMEとの相違）: 投稿は「Blenderより300倍小さい」と述べる一方、READMEはバイナリのフットプリントをBlender比で約530倍小さいと記載している。比較対象・測定条件の同一性は確認できない。 投稿はBlenderより300倍小さいと述べていますが、READMEはバイナリのフットプリントを約530倍小さいと記載しており、数値の対象・比較条件は一致するか確認できません。README記載の性能・サイズ比較は独立検証されていません。実用性と手順の再現性も未確認です。"
repo: "wrong-nebula/sculta"
stars: 14379
forks: 1182
open_issues: 140
size_kb: 21359
language: "Rust"
created: "2026-12-02"
updated: "2026-12-09"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/yousefrol/status/2129881095957090735"]
fetched_at: "2026-12-09T07:40:51.729243+00:00"
---

# Sculta

## 出来ること

- READMEによると、ScultaはAIエージェント向けのRust製ヘッドレス3Dポリゴンモデリングエンジンです。宣言型のSculta-Pipe言語、メッシュのブーリアン演算、ゼロGPUのプレビュー描画、GLB・OBJ・STLなどの入出力を備えると説明されています。CLI、WASM、MCPサーバーで利用する構成が記載されています。

## 目的・背景

- READMEは、ヘッドレスBlenderのメッシュモデリングやブーリアン処理を、コンパクトなRust製バイナリと宣言型パイプ言語で扱う目的を説明しています。サイズや速度、メモリ使用量などの比較値はREADME記載の主張で、独立した実測としては確認していません。

## 依存関係

- READMEのQuickstartには、npm経由でWASM版を使う方法と、Rustバイナリをビルドする方法が掲載されています。ネイティブ版の例ではRustのビルド環境が必要です。各環境の詳細なバージョン要件は、確認したREADME部分では特定できません。

## 実行条件

- READMEは、npm版をmacOS・Linux・Windowsで利用可能と説明しています。ネイティブ版の例はRustでのビルドを使用します。個別のOSや環境での動作は確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のnpm版の例は、`npx -y sculta-3d eval --strict --out flange.glb --render flange.png --draw flange.svg` にSculta-Pipeの入力を渡して実行します。ネイティブ版は、公式リポジトリをcloneし、`cargo build --release` の後に `./target/release/sculta eval` を実行する手順です。READMEに例示された入力はフランジ形状を作成し、GLB・PNG・SVGを出力します。

## 変更履歴

- 2026-12-09: 初回登録
