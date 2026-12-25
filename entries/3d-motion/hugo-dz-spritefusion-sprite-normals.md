---
name: "Sprite Fusion Sprite Normals"
genre: "3d-motion"
url: "https://github.com/Hugo-Dz/spritefusion-sprite-normals"
repo: "Hugo-Dz/spritefusion-sprite-normals"
stars: 916
forks: 69
open_issues: 2
size_kb: 736
language: "Rust"
created: "2026-10-19"
updated: "2026-10-20"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/BeyondTheBoxCN/status/2136100598919369176"]
fetched_at: "2026-12-25T00:56:48.457867+00:00"
---

# Sprite Fusion Sprite Normals

## 出来ること

- スプライトの輪郭と陰影から法線マップを生成する。PNG、GIF、APNGを入力でき、アニメーションでは法線アトラス、色アトラス、フレーム情報を出力する。CLIとWASMに対応する。

## 目的・背景

- 2Dスプライトを動的照明に反応させるための素材処理に利用できる。READMEによると色と形状から起伏を推定するため、描画済みのハイライトも表面の細部として反映される場合がある。

## 依存関係

- ソースビルドにはRust 1.85以上が必要。WASMビルドにはwasm32-unknown-unknownターゲットとwasm-bindgen CLI 0.2.126を使用する。

## 実行条件

- 入力上限は64 MiB、処理用パディングを含め4,194,304ピクセル。アニメーションは最大256フレーム、デコード後の合計4,194,304ピクセルまで。法線PNGはデータテクスチャとして扱い、エンジン側のsRGBサンプリングを無効にする。OS別の対応状況はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのディレクトリで `cargo build --release --locked` を実行する。生成されたCLIで `spritefusion-sprite-normals sprite.png -o sprite_n.png` を実行する。均一な32×32のシートには `--frame-size 32x32` を指定する。DirectX向けには `--normal-format directx` を指定する。

## 変更履歴

- 2026-12-25: 初回登録
