---
name: "pi-H3: Video Generation in 2–4 Steps Without a VAE Decoder"
genre: "article"
url: "https://hanshengchen.com/blog/pi-h3/"
published: "2026-11-10"
flags: ["unverified"]
risk_notes: "性能比較と画質・音質の評価は記事著者らによる報告。4GB RAM・6GB VRAMやVulkan GPU対応など、投稿文にあるnihuiのncnn実装の要件・機能はこの記事では確認できない。記事はpi-H3の評価環境としてNVIDIA B200/H100を記載し、速度向上の要因にFP8量子化を含めている。DWDは記事中で実験的と説明されている。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/NFT_Chen/status/2126623220745060815"]
fetched_at: "2026-11-28T15:32:54.179099+00:00"
---

# pi-H3: Video Generation in 2–4 Steps Without a VAE Decoder

## テーマ

- MiniMax H3を2または4回のサンプリングで生成し、最終ステップで画素を直接予測して動画VAEデコーダを省く研究プロジェクトpi-H3について、手法と評価を説明する記事。

## 著者の主張

- 著者らは、pi-Flow v2による少ステップ蒸留とDWD（Decoding Without a Decoder）を組み合わせたと説明する。記事では、単一のNVIDIA B200で5秒・768p・ステレオ音声の生成が2ステップで3.8秒、10秒動画が9.2秒と報告。また、比較した少ステップ版MiniMax H3モデルに対する画質・動き・音質の優位性も主張している。これらは著者らによる測定・評価である。

## 裏取り・注意点

- 記事は公開日を2026年11月10日とし、pi-H3 1.0のモデル重み・推論コード・ComfyUI対応は11月21日のリリースと記載している。速度評価の説明では、B200上のエンドツーエンド値は7リクエストの中央値で、モデル読み込み・コンパイル・ウォームアップ・MP4エンコードを除外。比較対象のSol-H3値は同論文からの引用とされる。別途、H100 80GBでの処理段階別測定も掲載されている。記事はMiniMax H3の高い圧縮率に対するDWDを「still experimental」と説明し、最適化の余地があるとしている。本文の評価は著者らの報告であり、独立した追試とは区別して読む必要がある。投稿文が述べるnihuiのncnn Vulkan版や4GB RAM・6GB VRAM要件については、この記事の根拠にならない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者らのpi-H3記事。本文に手法、リリース状況、測定条件、比較評価、制約、関連コード・モデルへのリンクが記載されている。https://hanshengchen.com/blog/pi-h3/

## 変更履歴

- 2026-12-04: 初回登録
