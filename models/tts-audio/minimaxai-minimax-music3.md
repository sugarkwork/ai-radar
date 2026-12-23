---
name: "MiniMax Music 3"
genre: "tts-audio"
url: "https://huggingface.co/MiniMaxAI/MiniMax-Music3"
model: "MiniMaxAI/MiniMax-Music3"
license: "MiniMax-Music3 Community License。利用・複製・改変・配布を許諾し、利用規約とAcceptable Use Policyの遵守を条件とする。商用製品・サービスではUIにモデル名を表示し、年間収益が合算で2,000万米ドルを超える場合は事前の書面承認が必要。第三者向け生成サービスには安全措置の義務がある。"
downloads: 5815
likes: 1571
created: "2026-08-07"
updated: "2026-10-26"
flags: ["unverified"]
risk_notes: "投稿は単一GPUでの実行を述べるが、公式資料間で実行条件が一致しない。Hugging FaceモデルカードのDiffusers欄はCPUオフロードと言語モデルのレイヤー単位ストリーミングで8GB GPUへの適合を記載する一方、公式GitHub READMEは推論に2基のCUDA GPUが必要と記載している。方式ごとの条件を確認し、単一GPUでの実行を一般化しないこと。投稿にある「全精度で24GB以内」とモデル規模の説明も、モデルカードの別記載と整合しないため、ここでは公式カード記載の条件のみ掲載。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/wquguru/status/2122910450111443289"]
fetched_at: "2026-12-23T15:19:22Z"
---

# MiniMax Music 3

## 出来ること

- 歌詞と音楽説明を入力して楽曲を生成するモデル。公式モデルカードは、最大5分のフル楽曲、32 kHz・16-bit・ステレオWAV出力を説明している。歌詞には[Verse]や[Chorus]などのセクションタグを付けられ、説明文ではジャンル、ボーカル、楽器、編曲などを指定できる。カードはこれらを生成制御としており、指定した歌詞や構成等が厳密に保証されるわけではないと明記している。

## 目的・背景

- MiniMaxのモデルカードによると、長期構成を扱う8B Global LLMと音響の細部を扱う0.6B Local LLMを組み合わせ、Flow MatchingとFlow-VAEによる合成を行う。これらの構成・効果は提供元の説明であり、独立評価ではない。

## 収録ファイル

- Hugging Faceのモデルリポジトリ MiniMaxAI/MiniMax-Music3。重みの個別ファイルやサイズはここでは列挙しない。

## 実行条件

- Hugging FaceモデルカードのDiffusers手順はCUDA推論を要求し、通常例は24GB以上、低VRAM例は自動CPUオフロードに加え言語モデルへのleaf-level group offloadingとuse_stream=trueを設定して8GB GPUに収めると説明する。公式GitHub READMEでは別方式のSGLang-Omniについて2基のCUDA GPUが必要と記載されている。実行方式ごとの要件を確認すること。モデルカードにはDiffusers PRの特定コミットを使うインストール例もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードのDiffusers低VRAM例では、ComponentsManagerでCUDAへの自動CPUオフロードを有効化し、MiniMaxAI/MiniMax-Music3を読み込んでbfloat16でコンポーネントをロードする。その後、pipe.language_modelにapply_group_offloadingを適用し、onload_deviceをcuda、offload_typeをleaf_level、use_streamをtrueにする。通常生成例は歌詞と音楽説明をpipeに渡し、audio_durationを指定して生成し、soundfileでWAV保存する。公式カードの説明ではこのオフロード設定は遅くなるが8GB GPUでも収まる。これは資料に掲載された手順であり、こちらでの実機再現を示すものではない。

## 変更履歴

- 2026-12-23: 初回登録
