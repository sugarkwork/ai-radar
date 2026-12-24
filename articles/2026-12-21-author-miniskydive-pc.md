---
name: "MiniSkydive: リアルタイムPC操作エージェントの技術報告"
genre: "article"
url: "https://arxiv.org/abs/2612.35593"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "性能値は論文著者による実験報告であり、この確認では独立再現していない。論文の主張と独立実測を区別して読むこと。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/crazyMLguy/status/2135875603761131569"]
fetched_at: "2026-12-24T04:14:07.000840+00:00"
---

# MiniSkydive: リアルタイムPC操作エージェントの技術報告

## テーマ

- 音声と画面を継続的に扱い、ユーザーが話している途中でもデスクトップ操作を進めるフルデュプレックス型コンピュータ操作エージェント MiniSkydive の設計と評価を扱う技術報告。

## 著者の主張

- 著者は、音声・映像の継続的な知覚と操作実行を分離し、即時実行と遅い計画を共通の文脈で連携させ、履歴の要約と必要時の呼び出しを組み合わせたと説明している。論文要旨では、OSWorld-Verified、Skydive-Arena、OmniInteractでの比較結果も報告されているが、これらは著者の実験結果であり独立確認済みの性能値ではない。

## 裏取り・注意点

- arXiv掲載ページで論文タイトル、著者、2026-12-21の提出日、要旨を確認。公式GitHub READMEにはmacOS 14以降、Xcode Command Line Tools、Python 3.11以降またはuvを使うソース実行手順があり、macOSを最も完成度の高い体験、Windows・Linux・Androidをプレビューと説明している。論文は設計・評価の資料で、配布物や実機動作をこの確認で検証したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文（arXiv）: https://arxiv.org/abs/2612.35593
公式リポジトリREADME: https://github.com/MiG-NJU/MiniSkydive/blob/main/README.md

## 変更履歴

- 2026-12-24: 初回登録
