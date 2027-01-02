---
name: "Apple Silicon MacでAMD/NVIDIA eGPUを利用するWindfallの紹介"
genre: "article"
url: "https://applech2.com/archives/20270102-windfall-for-apple-silicon-mac-amd-nvidia-egpu.html"
published: "2027-01-02"
flags: ["unverified"]
risk_notes: "BlenderやLLMの数値はWindfall作者のテストとして記事が紹介した値であり、この記事とは独立した実測ではない。記事では実験段階でSIP無効化が必要と説明している。公式READMEの要件はmacOS 26以降としており、記事の「macOS 27以降」と一致しないため、利用条件は公式READMEを参照。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/eyesmemorize/status/2139311069474750642"]
fetched_at: "2027-01-02T12:10:00.930447+00:00"
---

# Apple Silicon MacでAMD/NVIDIA eGPUを利用するWindfallの紹介

## テーマ

- Apple Silicon MacでThunderbolt/USB4接続のAMD/NVIDIA eGPUを使うmacOS用ドライバーWindfallと、Blender・ローカルLLMなどの利用例を紹介する記事。

## 著者の主張

- 記事は、Windfall作者Jeff Geerling氏のテストとして、Mac mini M4とNVIDIA RTX PRO 6000の組み合わせでBlenderレンダリングが内蔵GPUの約6.8秒から約0.95秒になったなどの値を掲載している。これらは記事が伝える作者側の測定結果で、独立検証済みの結果とは扱わない。

## 裏取り・注意点

- Windfall公式READMEはApple Silicon MacでmacOS 26以降、ThunderboltまたはUSB4のPCIeパススルー対応ドックと対応GPUを要件としている。公開パッケージの利用には現状SIP無効化が必要とREADMEに明記され、GPUごとにBlender Cycles等の対応状況も異なる。記事のmacOS 27以降という要件表記とは差がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [対象記事](https://applech2.com/archives/20270102-windfall-for-apple-silicon-mac-amd-nvidia-egpu.html)（公開日・記事記載の内容）、[Windfall公式README](https://github.com/geerlingguy/windfall)（対応条件・制約・GPU別機能表）。

## 変更履歴

- 2027-01-02: 初回登録
