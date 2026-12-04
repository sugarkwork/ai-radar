---
name: "Looped DeepSeek-V4.1: Making a 552B Frontier Model Smarter and Faster (and Rescuing 1.75-Bit Local Macs)"
genre: "article"
url: "https://blog.tiltastech.com/projects/looped-deepseek-v41-recurrent-depth/"
published: "2026-12-02"
flags: ["unverified"]
risk_notes: "性能、ベンチマーク、必要環境、費用は記事著者の報告であり、独立に検証したものではない。記事本文の取得はWeb検索結果のインデックス経由で、指定URLを直接開けなかった。アダプター容量は投稿文の132 MBに対し、記事では約135 MB（FP32）／約71 MB（BF16）と記載されている。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/realfxw/status/2128157251408130055"]
fetched_at: "2026-12-03T00:20:44.230657+00:00"
---

# Looped DeepSeek-V4.1: Making a 552B Frontier Model Smarter and Faster (and Rescuing 1.75-Bit Local Macs)

## テーマ

- DeepSeek-V4.1-Flash-1017（552B MoE）の凍結した基盤重みを保ったまま、中間層に再帰ループアダプターを追加する手法。記事では、推論時に中間層を複数回通すことで、生成トークン数を抑えながら精度を高める試みを説明している。

## 著者の主張

- 著者は、LiveCodeBench v6の33問で全精度モデルの正答率が75.8%から84.8%に上がり、最難関13問では61.5%から84.6%になったと報告。思考トークンは16,979から12,436へ減少したという。また、1.75-bit量子化モデルとLoopCDを組み合わせ、MacBook Pro上で33問中25問を解き、全精度クラウド版と同じ成績になったと述べている。これらは記事著者による評価結果。

## 裏取り・注意点

- 記事の構成説明では、L24–35の12層をループ対象とし、基盤重みは凍結、アダプターは約35Mパラメーターとされる。Mac向け手順はApple Silicon、macOS 26.2以降、通常64 GB以上（48 GBは試験的）を条件として挙げ、既存の量子化重みを再利用できる場合があると説明。CUDA向けにはvLLMプラグインも案内している。投稿文の「132 MB」は記事本文の約135 MB（FP32）または約71 MB（BF16）と一致しない。評価条件やハードウェア別の再現性は独立に確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [記事：Looped DeepSeek-V4.1](https://blog.tiltastech.com/projects/looped-deepseek-v41-recurrent-depth/)（Jason Titus、2026-12-02）。記事内にMac/CUDA向けインストーラー、評価キット、トレーナー、vLLMプラグインへの案内がある。

## 変更履歴

- 2026-12-04: 初回登録
