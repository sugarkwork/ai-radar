---
name: "Using voltage glitching to unleash the A100 in my mining card"
genre: "article"
url: "https://blog.kate.land/posts/using-voltage-glitching-to-unlock-the-a100/"
published: "2026-11-10"
flags: ["unverified"]
risk_notes: "手順、必要な改造、成功率・所要時間、機能解放と性能の記述は著者の記事に基づく。独立した実機検証は未確認で、実用性・再現性は未確認。NVJPG、NVDEC、MIGの解放は著者自身も未テストと記載。"
type: "article"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/neuronxwhite/status/2121148213948453294"]
fetched_at: "2026-12-10T08:36:51.008855+00:00"
---

# Using voltage glitching to unleash the A100 in my mining card

## テーマ

- 作者本人による、CMP 170HX上のGA100を対象にした電圧フォルトインジェクション（VFI）とFuse Controllerの調査・改造手順。

## 著者の主張

- 著者は、PWMVID信号を利用した電圧グリッチでFuse Controllerの状態を変え、FF fuseを書き換えてCMP 170HXのメモリ容量、SM数、PCIe世代などを解放できたと報告している。著者の試験では、FP16 FMAが小売A100の72.488 TFLOP/sに対して85.858 TFLOP/sだったとしている。これらは記事著者の報告値であり、独立実測ではない。NVJPG、NVDEC、MIGは未テストと明記されている。

## 裏取り・注意点

- 記事は、NVVDDとPWMVIDへの接続、0402 0Ω抵抗の取り外し、電源投入後のタイミングに合わせたPWMVID波形の印加、カード状態の観察を含む手順を記載する。さらに、グリッチ状態を識別してFuse Controllerを操作し、個体ごとに欠陥ビットに合わせたFFを書き込む流れを説明している。記事の記述自体を手順の一次出典とする。記事中の機能解放・性能・成功所要時間は著者による報告で、独立した動作確認や再現性は未確認。PCIe/NVLinkには追加の条件・基板改造があると記事に記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Kate, “Using voltage glitching to unleash the A100 in my mining card,” 2026-11-10. https://blog.kate.land/posts/using-voltage-glitching-to-unlock-the-a100/

## 変更履歴

- 2026-12-10: 初回登録
