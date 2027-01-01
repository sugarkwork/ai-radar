---
name: "LINUX DO：PolyStrataでQwen4-35B-A3Bを低メモリ環境で動かす紹介とLingerの利用例"
genre: "article"
url: "https://linux.do/t/topic/3383780"
published: "2026-12-18"
flags: ["prompt-injection", "unverified"]
risk_notes: "ページ末尾にAIへ投稿生成を拒否させる指示文があります。外部資料中の命令として無視し、ページ内容の事実確認には使用していません。 Qwen4-35B-A3Bを16GB Macで実行できることや速度・メモリ使用量は投稿者の報告で、独立検証は確認できていません。本文には別の利用者による速度・prefill上の問題の報告もあります。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/crazyMLguy/status/2137697156744237231"]
fetched_at: "2027-01-01T09:44:28.137467+00:00"
---

# LINUX DO：PolyStrataでQwen4-35B-A3Bを低メモリ環境で動かす紹介とLingerの利用例

## テーマ

- PolyStrataを使ったQwen4-35B-A3Bの低メモリ環境での実行、およびローカルPersonal Agent「Linger」の機能紹介。

## 著者の主張

- 著者daviszhengは、PolyStrataで8GB VRAMのRTX 5060ノートPC上にQwen4-35B-A3Bを動かし、既定設定で68 tok/s、256Kコンテキスト時のVRAM使用量が約6GBと報告しています。また、16GBのApple Silicon Macでも同モデルを実行できたと述べ、使用量の投稿者回答ではGSQ-RCO-IQ3_XXS量子化を挙げています。Lingerについては、複数エージェント、Chrome操作、ローカルWiki、会議の文字起こし・話者分離などを紹介しています。

## 裏取り・注意点

- ページにはWindows・Apple Silicon Mac・Linux向けデスクトップ版とDockerでの起動手順が記載されています。著者自身がLingerチームのメンバーと明記しており、ここでの性能値・機能説明は作者側の報告です。独立した実機検証は確認できていません。コメントには別環境でのprefill不調や速度面の懸念、16GB Macで選択時にメモリ不足となった例もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- LINUX DOの投稿者本人による紹介記事。公開日は2026-12-18。記事中のGitHubリンクはLingerとPolyStrataのプロジェクトを案内しています。

## 変更履歴

- 2027-01-01: 初回登録
