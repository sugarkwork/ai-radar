---
name: "Sakuga-Repair：背景を保ったままアニメの作画をコマ単位で修正する手順と検証方法"
genre: "article"
url: "https://vfx-desk.com/articles/sakuga-repair"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2138106932418552033"]
fetched_at: "2026-12-31T08:38:32.060956+00:00"
---

# Sakuga-Repair：背景を保ったままアニメの作画をコマ単位で修正する手順と検証方法

## テーマ

- Sakuga-Repairを使い、動く背景を保ちながら一部の作画を修正する手順と、書き出し後に画素・マット範囲・コマ時刻・音声を照合する方法を解説する記事。

## 著者の主張

- 記事は、近くのコマから目などの部分やキャラクター全体を位置合わせして移す方法、OpenCV処理で線を整える方法、最大4枚を2×2に並べたPNGを外部ソフトで修正して戻す方法を説明する。修正候補は推定されるが、採用するコマは人が決める。記事によれば、本番用MOVは可逆圧縮H.264 RGBで、書き出し後に8bit RGBとして読み直し、未編集画素、マット範囲、コマ時刻、音声を照合する。

## 裏取り・注意点

- 公式READMEにも近傍コマからの転写、2×2 PNGの往復、OpenCVによる輪郭補正、lossless H.264 RGBのMOV出力とフレーム単位のRGB検証が記載されており、記事の手順説明と概ね一致する。READMEはPython 3.12をreference environmentとしており、uvとPATH上のffprobeを含むFFmpegを要求する。記事にあるPython 3.11〜3.14の範囲全体はREADMEから確認できない。Harbor Runは意図的にぼかした絵とぼかす前の絵を使う制御例で、一般のアニメ素材に対する修復精度を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（公開日を確認）: https://vfx-desk.com/articles/sakuga-repair
公式リポジトリREADME: https://github.com/cheapbutsimilar/Sakuga-Repair

## 変更履歴

- 2026-12-31: 初回登録
