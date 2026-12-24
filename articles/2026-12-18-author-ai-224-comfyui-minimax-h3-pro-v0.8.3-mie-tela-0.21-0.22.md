---
name: "生成AI研究室(224)：ComfyUI-MiniMax-H3-Pro v0.8.3 と Mie-Tela 0.21/0.22 の更新解説"
genre: "video-gen"
url: "https://make-profit.net/2026/12/18/genai-lab-224-comfyui-minimax-h3-pro-v0-8-3-dec-17-fast-sampling-rtx-5080-768p-8-0s-step-3-3x-2k-19-4s-step-5-9x-remake-chunked-sampler-latent-hold-master-72-74-examples-media-pack-mie-tela-0-21-0-spe/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "掲載された速度・時間短縮値は各作者の報告で、記事執筆者による独立測定ではない。Mie-Telaの効果測定は各条件1回と記載され、ばらつきや再現性は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Phantom_202601/status/2133693079748239472"]
fetched_at: "2026-12-24T23:27:59.414856+00:00"
---

# 生成AI研究室(224)：ComfyUI-MiniMax-H3-Pro v0.8.3 と Mie-Tela 0.21/0.22 の更新解説

## テーマ

- ComfyUI向けMiniMax H3ノードパック2件、ComfyUI-MiniMax-H3-Pro v0.8.3とMie-Tela 0.21.0/0.22.0の更新内容を紹介する記事。

## 著者の主張

- 記事によると、H3-Pro v0.8.3はFast Sampling、RemakeのChunked Samplerによる潜在保持、Character Referencesのbatch 1などを追加・改善。記事は作者公表値として、RTX 5080 16GBで768pが8.0秒/step、2Kが19.4秒/stepと記載する。Mie-Tela 0.21.0はTela Spectral Settingsノードを追加し、作者測定ではDiT合計が137.15秒から112.42秒、ワークフロー全体が172.79秒から148.59秒になったとする。0.22.0の変更としてFFmpeg/FFprobeの個別確認なども紹介。これらは記事が伝える作者の報告であり、独立実測の結果ではない。

## 裏取り・注意点

- 記事の公開日表示は2026-12-18、2026-12-20。本文は「数字は作者の公表値で、当方は未実測」と明記し、Mie-Telaの測定は各1回としている。記事末尾はH3-ProとMie-Telaの公式GitHubリポジトリのReleasesとcommitを出どころとして挙げる。記事内には手順やバージョン別の変更点、Spectral Settingsの併用不可条件が記載されている。測定条件の再現性と他環境での効果は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文および記事が出どころとして示す作者のGitHub資料を参照。

## 変更履歴

- 2026-12-24: 初回登録
