---
name: "h3-t6000：16GB M1 ProでMiniMax H3を動かす自作エンジンの技術解説"
genre: "article"
url: "https://make-profit.net/2026/12/11/genai-lab-180-h3-t6000-bare-metal-minimax-h3-engine-apple-m1-pro-16gb-c11-metal-amx-direct-ane-tri-silicon-no-pytorch-dit-peak-ram-2-6gib-640x384-124f-4-step-w4-451s-end-to-end-10-min-11-29-tflops-3-4/"
published: "2026-12-11"
flags: ["unverified"]
risk_notes: "記事によれば、性能・メモリ値はエンジン作者の自己申告で第三者の再現はなく、掲載者も未検証。また、記事確認時点で対象リポジトリにLICENSEファイルがないと記載されている。利用・再配布条件は記事から確定できない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2131150118179262591"]
fetched_at: "2026-12-27T22:57:22.749802+00:00"
---

# h3-t6000：16GB M1 ProでMiniMax H3を動かす自作エンジンの技術解説

## テーマ

- 16GBのApple M1 Pro上でMiniMax H3の各段を動かす自作エンジンh3-t6000について、メモリを抑える構成と作者報告の性能値を紹介する記事。

## 著者の主張

- 記事は、C11／Objective-C++／Metalを用い、PyTorchやDiffusersを使わずにDiT、Qwen3-VL、VisualVAE、AudioVAEを動かしたという作者の報告を整理している。紹介されている工夫は、NVMeから重みを計算と並行して読み込むこと、AdaLNパラメータの圧縮、Metal・AMX・Neural Engineの同時利用、疎注意の利用など。作者報告として、640×384・124フレーム・4ステップW4で全体601.6秒、DiTのピークRAM 2.63GiBなどの数値を掲載している。これらは記事中で作者の自己申告として扱われている。

## 裏取り・注意点

- 記事の公開日は2026-12-11。記事はREADME（2026-12-11時点）を参照したとし、第三者による再現はなく掲載者自身も未検証と明記している。対象リポジトリのLICENSEファイルがないとの記載もあるため、利用・再配布条件は別途確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文および記事が参照したh3-t6000のREADME（記事記載、2026-12-11時点）。記事URL：https://make-profit.net/2026/12/11/genai-lab-180-h3-t6000-bare-metal-minimax-h3-engine-apple-m1-pro-16gb-c11-metal-amx-direct-ane-tri-silicon-no-pytorch-dit-peak-ram-2-6gib-640x384-124f-4-step-w4-451s-end-to-end-10-min-11-29-tflops-3-4/

## 変更履歴

- 2026-12-27: 初回登録
