---
name: "ae-in-python：Pythonで動画の物体消去・手ぶれ補正などを扱う"
genre: "article"
url: "https://vfx-desk.com/articles/ae-in-python"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2135275632254951625"]
fetched_at: "2026-12-23T22:29:22.700873+00:00"
---

# ae-in-python：Pythonで動画の物体消去・手ぶれ補正などを扱う

## テーマ

- Pythonから物体消去、マスク追従、手ぶれ補正、スローモーション、キーイングなどを呼び出す方法を紹介する記事。導入は Cray5TP/ae-in-python を取得し、リポジトリ内で `pip install -e .` を実行する。READMEでは `from aepy import synth, remove`、`frames, clean, masks = synth.pan_clip(24)`、`filled, stats = remove.remove(frames, masks)` の例を掲載。フレームは0〜1のfloat32 RGB配列、マスクはbool配列。

## 著者の主張

- 記事は11種類の処理をCPUで呼べると紹介。物体消去では別フレームを位置合わせして隠れた領域を埋め、どのフレームにもない画素はインペイントする。スローモーションには外部の補間関数を渡せる。READMEの作者計測として、生成映像の消去領域の平均絶対誤差0.0057、フレーム単位のインペイントでは0.0759と報告している。

## 裏取り・注意点

- unverified。実用性と再現性は未確認。READMEとpyproject.tomlはPython 3.10以上、numpy 1.24以上、opencv-python 4.8以上を示し、LICENSEはMIT。記事ではWindows 11での作者計測を紹介している。ほかのOSでの動作は不明。計測は生成映像に限られ、実写での品質は示されていない。消去には別フレームから隠れた領域が見えることと、おおむね平面の背景が必要。RIFEとSAM2は任意の外部関数の例で、同梱されない。導入やベンチマークは実行していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [VFX DESK 原記事](https://vfx-desk.com/articles/ae-in-python)／[公式README](https://github.com/Cray5TP/ae-in-python)／[依存関係・Python要件](https://github.com/Cray5TP/ae-in-python/blob/main/pyproject.toml)／[LICENSE](https://github.com/Cray5TP/ae-in-python/blob/main/LICENSE)

## 変更履歴

- 2026-12-23: 初回登録
