---
name: "AtomicChat Mistral Multimodal Embed 1B (Clipstral) GGUF"
genre: "rag"
url: "https://huggingface.co/AtomicChat/Mistral-Multimodal-Embed-1B-GGUF"
model: "AtomicChat/Mistral-Multimodal-Embed-1B-GGUF"
license: "apache-2.0"
downloads: 6664
likes: 10
created: "2026-11-30"
updated: "2026-11-30"
flags: ["unverified"]
risk_notes: "投稿者は0.5 GB RAMでの実行と、EmbeddingGemma 2より写真で誤りが1.5倍少ないことを述べているが、配布ページで確認できるのはQ3_Kの重みファイル569.3 MBと、Flickr30k／MSR-VTTでの検索評価。必要RAMや投稿の比較条件・指標は確認できない。配布ページ自身もこの独自構造のGGUFについてllama.cppとAtomic Chatでの推論を未確認としている。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/atomic_chat_hq/status/2127429541866225765"]
fetched_at: "2026-12-15T08:13:15Z"
---

# AtomicChat Mistral Multimodal Embed 1B (Clipstral) GGUF

## 出来ること

- 配布者の説明では、テキスト・画像・動画を正規化された1,024次元ベクトルにし、内積でテキストと画像・動画の類似度を計算する。配布者が示す評価では、Q3_KはFlickr30kのtext→image R@1が80.14%、MSR-VTTのtext→video R@1が63.67%。これは配布者の評価結果であり、独立実測ではない。

## 目的・背景

- MistralのClipstralをGGUFへ量子化した配布物。配布者によれば、キャリブレーションにはFlickr30kの訓練画像・キャプションとMSR-VTTの訓練動画・キャプションを使い、評価にはFlickr30kのテスト画像1,000件とMSR-VTTのテストクリップ256件を使った。動画は最大8フレームを均等にサンプリング。

## 収録ファイル

- 配布ページでQ3_K 569.3 MB、Q2_K 467.4 MB、Q4_0 701.1 MB、Q8_0 1,321.5 MBを確認。配布者によると、モデルと推論コードはMistral由来、キャリブレーションとGGUF変換はAtomicChatによる。

## 実行条件

- 配布者掲載のCPU手順はPython依存パッケージ（PyTorch 2.9.1、torchvision 0.24.1、Transformers 5.17.0、gguf 0.19.0等）と同梱Pythonローダーを使う。メモリマップしたGGUFから線形層をFP32へデコードして行列積する旨の説明がある。必要RAMの記載は確認できない。

対応言語: Mistralの公式資料はテキスト塔を多言語対応と説明し、XM3600の36言語評価を掲載。GGUF配布ページだけでは個別言語の対応範囲・条件を特定できない。（出典: https://github.com/mistral/mistral-multimodal-embed）
日本語対応: 日本語を個別に名指しした対応可否は確認できず不明。公式READMEは多言語テキストとXM3600の36言語評価を説明するが、確認できた該当箇所だけでは日本語の範囲・性能を確定できない。（出典: https://github.com/mistral/mistral-multimodal-embed）

## 使い方

- 配布ページの例では、依存パッケージをインストールし、Hugging Face CLIで対象リポジトリからPython・JSON・GGUFファイルを取得してローカルディレクトリへ保存する。例示コードでload_clipstralからQ4_0を読み、AutoTokenizerでテキストをトークン化してget_text_featuresを呼ぶ。画像はAutoImageProcessorのCPUテンソルをget_image_featuresへ渡し、動画は処理済みフレームを時系列順に積んでget_video_featuresへ渡す。Q3_Kを使う場合は、例のQ4_0ファイル名を取得・読み込み対象のQ3_Kファイルに合わせる。記事にあるファイル取得やコード実行は未実施。

## 変更履歴

- 2026-12-15: 初回登録
