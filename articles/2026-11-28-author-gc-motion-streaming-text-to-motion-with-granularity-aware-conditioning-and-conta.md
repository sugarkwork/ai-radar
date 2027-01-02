---
name: "GC-Motion: Streaming Text-to-Motion with Granularity-Aware Conditioning and Contact-Guided Decoding"
genre: "3d-motion"
url: "https://arxiv.org/abs/2611.38624"
published: "2026-11-28"
flags: []
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2129954089719259166"]
fetched_at: "2027-01-02T10:00:33.924679+00:00"
---

# GC-Motion: Streaming Text-to-Motion with Granularity-Aware Conditioning and Contact-Guided Decoding

## テーマ

- 逐次到着するテキスト指示から連続モーションを生成する際の、時間粒度が異なるキャプションの学習への取り込み方と、接地足の滑りを抑える因果的デコード方法。

## 著者の主張

- 論文は、時間に整列した説明文を個別トークンの学習に使い、クリップ全体や動作カテゴリのキャプションをウィンドウ単位の学習に使う granularity-aware conditioning を提案する。また、予測した足接触と足の運動学から水平ルート変位を調整する contact-guided decoder を提案。著者らの実験では、生成器と潜在表現を固定した条件で stance-ankle speed の中央値が 5.08 cm/s から 1.44 cm/s に低下し、4つのストリーミングベースラインとの比較でテキスト適合性・滑らかさ・物理指標が高かったと報告している。これは論文内の著者報告であり、独立した再測定ではない。

## 裏取り・注意点

- arXiv本文の手法節には、細粒度ラベルを各トークンへ割り当て、クリップ・クラス単位の説明を全ウィンドウ denoising に使う学習構成、ならびに予測接触と足運動からルート変位を組み立てるデコード手順が記載されている。本文によると、生成は4フレーム単位でコミットされ、コミット済みフレームは変更しない。論文は LimX Oli 実機でのオンボード実行も報告しているが、ここでの採用根拠は論文自体の記述であり、実機・デモの独立動作確認や手順の再現確認は行っていない。論文は境界推定の不確実さ、追加データによるテキスト適合性の伸びが限定的な点、滑り低減に伴う自然さ・姿勢忠実度の低下を限界として挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文（arXiv HTML）: https://arxiv.org/html/2611.38624
論文概要・提出日: https://arxiv.org/abs/2611.38624

## 変更履歴

- 2027-01-02: 初回登録
