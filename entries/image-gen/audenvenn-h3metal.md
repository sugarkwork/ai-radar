---
name: "h3metal"
genre: "image-gen"
url: "https://github.com/audenvenn/h3metal"
repo: "audenvenn/h3metal"
license: "Apache-2.0"
stars: 3
language: "Python"
created: "2026-11-12"
updated: "2026-11-20"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 1960
archived: false
flags: ["unverified"]
risk_notes: "性能値はREADME記載の作者測定であり、独立検証ではない。M5/M6級GPU向けで、M1〜M4は未テストとREADMEに記載。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122209557787054418"]
fetched_at: "2026-12-21T16:37:52.627005+00:00"
---

# h3metal

## 出来ること

- Apple silicon搭載Macで、Z-Image-Turbo、FLUX.2 [klein] 4B/9B、MiniMax-H3-Imageによる画像生成に対応するとREADMEに記載。参照画像を使った編集や、一部モデルでのLoRA適用も説明されている。性能値は作者による単一のMacでの測定。

## 目的・背景

- M5/M6級GPUの行列演算ユニット向けに独自のMetalエンジンを用意し、モデルの行列積とattentionを実行するプロジェクト。READMEは測定ピーク性能の73〜80%としている。

## 依存関係

- READMEに記載された導入条件はApple silicon、Metal 4対応のmacOS 26以降、Python 3.10以降。配布wheelにはコンパイル済みGPUランタイムが含まれる。ソースから導入する場合はXcode command line toolsが必要で、pipがCMakeとNinjaを取得するとされる。

## 実行条件

- M5/M6級GPU向けで、M1〜M4は行列演算ユニットがなく未テスト。MiniMax-H3-Imageは公式チェックポイント約125 GBの取得とMac上での変換が必要とREADMEに記載。モデルごとにライセンス条件が異なるため、利用前に各モデルのライセンス確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: `pip install https://github.com/audenvenn/h3metal/releases/download/v0.6.4/h3metal-0.6.4-py3-none-macosx_26_0_arm64.whl`、`h3metal download --model flux2-klein-4b`、`h3metal generate -p "A red fox in fresh snow at sunrise" -o fox.png`。この手順はREADMEに記載されたもので、こちらで実行確認していない。

## 変更履歴

- 2026-12-22: 初回登録
