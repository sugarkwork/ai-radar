---
name: "呪い / 祝い (Noroi / Iwai)"
genre: "other"
url: "https://github.com/ChetasLua/noroi-iwai"
repo: "ChetasLua/noroi-iwai"
license: "unknown"
stars: 195
language: "Python"
created: "2026-11-24"
updated: "2026-11-24"
forks: 26
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1421
archived: false
flags: ["unverified"]
risk_notes: "READMEは非公式ファン作品と明記し、原作者・権利者の承認を受けていないとしている。リポジトリのライセンスはAPI上unknown。映像・音声を実際に生成した独立確認は行っていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2125473824464621705"]
fetched_at: "2026-12-28T13:33:39.077008+00:00"
---

# 呪い / 祝い (Noroi / Iwai)

## 出来ること

- READMEによると、Pythonで映像を描画・アニメーションし、Node.jsで音楽、合成音声、効果音、ミックスを生成して114秒のファンフィルムを組み立てる。映像は1920×1080、24 fps、37ショット。3D頭部や骨格からの人物表現、手、背景、エフェクトの実装箇所もREADMEに案内されている。

## 目的・背景

- 『呪術廻戦』の世界を舞台にした、作画・アニメーション・楽曲・歌唱をコードで制作する非公式ファン作品。READMEは画像モデル、画像ファイル、音声サンプル、TTS、画面上のフォントを使わないと説明している。

## 依存関係

- README記載の映像環境はPython 3.12、NumPy、OpenCV、pycairo、SciPy、Pillow、Numba、FFmpeg、PySoundFileで、conda-forge経由のmicromambaを使う。音声処理はNode.js 24以上と記載。

## 実行条件

- README記載ではリポジトリルートから実行する。pycairoにmacOS用wheelがないためconda-forge環境を使うとしている。初回は映像プレートのキャッシュ生成に時間がかかる。実行環境での動作は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: micromambaで`.mm/env`にPython 3.12と依存パッケージを作成し、`./.mm/env/bin/python tools/film.py --jobs 6`で映像を描画する。音声は`node audio/voice.mjs --all 4`、`node audio/band.mjs all`、`node audio/mix.mjs`を実行し、`./.mm/env/bin/python tools/film.py --assemble`で`dist/noroi-iwai.mp4`にまとめる。手順の再現結果は未検証。

## 変更履歴

- 2026-12-28: 初回登録
