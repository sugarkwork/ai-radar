---
name: "MVTrack4Gen: Multi-View Point Tracking for Persistent 4D Video Generation"
genre: "article"
url: "https://cvlab-kaist.github.io/MVTrack4Gen/"
published: "2026-06-24"
flags: ["unverified"]
risk_notes: "公開コードは記事上で「Coming Soon」とされ、再現可能な実行手順や実用時の条件は確認できていない。数値・効果は著者らが改訂原稿に基づいて掲載した報告で、独立検証ではない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/tokufxug/status/2135185465196281963"]
fetched_at: "2026-12-22T05:46:53.307171+00:00"
---

# MVTrack4Gen: Multi-View Point Tracking for Persistent 4D Video Generation

## テーマ

- MVTrack4Genは、単眼の参照動画から新しい視点の動画を生成する際に、複数視点の点追跡を幾何・動きの教師信号として使う研究手法。紹介記事では、カメラ情報をPlücker ray mapとして符号化し、トラッキングヘッドで両動画の点と可視性を予測、追跡損失と対応損失を拡散目的に加えて学習すると説明している。

## 著者の主張

- 著者らは、推論時には追跡ヘッドをオフにして参照動画とカメラ情報から新視点を生成でき、明示的な3Dシーン再構成を必要としないと説明する。また、DAVIS動画50本と各10経路の計500組で、ReCamMasterおよびReDirectorにMVTrack4Genを加えた場合のMotion・MEt3R指標が改善したと報告している。これらは記事および改訂原稿に記載された著者の報告であり、独立実測ではない。

## 裏取り・注意点

- 記事は手法と評価結果を説明する研究紹介で、利用者向けの導入・実行手順は掲載していない。記事上のコードリンクは「Coming Soon」。したがって、記事だけから実装の入手性や再現性、一般利用での効果は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [研究紹介記事](https://cvlab-kaist.github.io/MVTrack4Gen/)。記事は対象研究の公開プレプリントを案内し、公開ページのBibTeXには2026年の年が記載されている。プレプリント一次資料の投稿日は2026-06-24。

## 変更履歴

- 2026-12-22: 初回登録
