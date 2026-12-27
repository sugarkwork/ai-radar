---
name: "Collective-Variable Stein Variational Gradient Descent for Free Energy Surface Exploration"
genre: "article"
url: "https://arxiv.org/abs/2610.27429"
published: "2026-10-20"
flags: ["unverified"]
risk_notes: "プレプリントで、記載された検証・サンプリング効率は著者らの報告であり、独立した実機評価は確認していない。実用上の適用範囲は本文で示されたテスト（最大4 CV、トリペプチドはペアごとの射影比較）に限られ、より高次元での実用性は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/peter_xie3/status/2124871261297729849"]
fetched_at: "2026-12-27T14:24:01.163012+00:00"
---

# Collective-Variable Stein Variational Gradient Descent for Free Energy Surface Exploration

## テーマ

- 集団変数（CV）空間で自由エネルギー面を探索する、制約付き分子動力学（MD）とStein変分勾配降下（SVGD）を組み合わせたCV-SVGD手法。

## 著者の主張

- 著者らは、CV位置ごとの局所平均力を並列の制約付きMDで推定し、その平均力と粒子間のカーネル反発を用いてCV空間の粒子群を更新する方法を提示している。手順は、CVと粒子を設定し、粒子位置の周辺で制約付きMDを実行、平均力を集め、SVGDで粒子を更新して反復し、得られた平均力から自由エネルギー面を再構成する。解析可能な二重井戸モデルと、水中アラニンジペプチド（二次元CV）・トリペプチド（四次元CV）で検証し、粒子分布と再構成面が参照に合致し、参照アンブレラサンプリングより総MDサンプリング量が少なかったと報告している。著者らは採用を助けるオープンソースPython実装も提供したと述べている。

## 裏取り・注意点

- arXivの一次資料で著者、題名、2026-10-20の投稿日、要旨の手法・検証対象を確認。上記の手順と性能は論文に記載された著者らの報告であり、独立検証済みの結果として扱わない。トリペプチドの検証は四次元面全体の参照ではなく二次元射影ごとの比較であり、より高次元での実用限界は未確定。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ（要旨・投稿履歴）: https://arxiv.org/abs/2610.27429

## 変更履歴

- 2026-12-27: 初回登録
