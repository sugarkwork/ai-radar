---
name: "Being Before Seeing: Persistent Video Worlds on Geometric Scaffolds"
genre: "article"
url: "https://yihua7.github.io/OnTo-website/"
published: "2026-12-04"
flags: ["unverified"]
risk_notes: "コードとモデル重みは「coming soon」と記載されている。PSNR等の数値は著者らがページで報告した実験結果であり、独立検証ではない。水面など変化し続ける表面では、メモリにより変化が抑えられる制約を著者らが記載している。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130678874098860222"]
fetched_at: "2026-12-28T09:56:22.631746+00:00"
---

# Being Before Seeing: Persistent Video Worlds on Geometric Scaffolds

## テーマ

- Onto（Being Before Seeing）は、明示的な3Dスキャフォールドを使ってカメラ制御と空間的な外観メモリを扱う、持続性のある動画ワールドに関する研究。

## 著者の主張

- プロジェクトページによると、スキャフォールドからレンダリングした深度を動画生成に与え、生成された外観特徴をボクセル面などに保存して再訪時に読み戻す。スキャフォールドは操作、物理シミュレーション、ゲームロジックにも使えると説明されている。著者らは125ルートの正確なカメラ姿勢への帰還でClosure PSNR 24.60 dB、メモリを無効にした場合17.85 dBと報告。

## 裏取り・注意点

- プロジェクトページには手法の説明、比較表、評価条件、可視化例があり、論文へのリンクも掲載。ページ上ではコードとモデル重みは未公開（coming soon）。数値や機能の記述は著者らの報告として扱い、独立実測とは区別する。著者らは、水面のように変化し続ける表面ではメモリが変化を抑える場合があると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- プロジェクトページ: https://yihua7.github.io/OnTo-website/
論文と公開日: https://arxiv.org/abs/2612.07009

## 変更履歴

- 2026-12-28: 初回登録
