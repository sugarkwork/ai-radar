---
name: "anima"
genre: "other"
url: "https://github.com/atomicptr/anima"
repo: "atomicptr/anima"
license: "MIT"
stars: 52
language: "Odin"
created: "2024-04-10"
updated: "2026-10-31"
forks: 5
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 303
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125379186462171179"]
fetched_at: "2026-12-28T07:37:30.689069+00:00"
---

# anima

## 出来ること

- 2Dスプライトシートのフレームを均一な矩形グリッドで定義し、指定した時間ごとにフレームを切り替えるアニメーションを作成できる。ワンショット再生、再生終了時のコールバック、水平・垂直反転に対応。レンダラーから独立したコアと、Raylib、SDL3、karl2d向けの実装がREADMEに記載されている。

## 目的・背景

- READMEでは、LÖVEのanim8に着想を得た、Odin向けの2Dアニメーションライブラリと説明されている。

## 依存関係

- READMEに記載されたレンダラー連携はRaylib、SDL3、karl2d。karl2dを使う場合は、karl2dをanimaのルートモジュールと同じ階層に置く必要がある。個別のバージョン要件はREADMEに記載されていない。

## 実行条件

- Odinプロジェクトへanimaディレクトリをコピーしてパッケージとして利用する。READMEにはRaylib、SDL3、karl2dの例が掲載されている。Odinや各レンダラーの対応バージョンはREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. プロジェクト内へanimaディレクトリを配置し、使わないレンダラー用サブディレクトリを必要に応じて削除する。
2. Odinコードで`anima`と利用するレンダラー用モジュールをimportする。
3. `anima.new_grid`でフレーム寸法と画像寸法を指定し、`anima.grid_frames`で列・行の範囲を選ぶ。
4. `anima.new_animation(frames, duration)`でアニメーションを作り、ループ内で`anima.update(animation, dt)`を呼び、レンダラー用の描画関数で表示する。
5. 利用後に`anima.destroy_animation(animation)`を呼ぶ。

## 変更履歴

- 2026-12-28: 初回登録
