---
name: "EverWorld-Omni-1.0-ComfyUI"
genre: "video-gen"
url: "https://huggingface.co/EverWorld/EverWorld-Omni-1.0-ComfyUI"
model: "EverWorld/EverWorld-Omni-1.0-ComfyUI"
license: "other"
downloads: 7818
likes: 6
created: "2026-12-24"
updated: "2026-12-25"
flags: ["unverified"]
risk_notes: "重みはMiniMax H3 Community License Agreementの対象。公式READMEはEU、英国、韓国、米国を適用地域から除外している。対象のHugging Face配布ページ本文は取得できず、実際のファイル一覧とサイズは未確認。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/SlipperyGem/status/2136319650233458747"]
fetched_at: "2026-12-25T14:36:37Z"
---

# EverWorld-Omni-1.0-ComfyUI

## 出来ること

- 作者の公式READMEによると、MiniMax-H3から調整した33Bモデルを単一の生成器として使い、テキスト、開始フレーム、開始・終了フレーム、画像・動画・音声などの参照入力に対応する4モードで、24 fpsの動画と同期した32 kHzステレオ音声を生成する。ComfyUI向けにbf16、fp8_scaled、int8_convrotの重みと4つのスターターワークフローJSONを案内している。

## 目的・背景

- EverWorldは、MiniMax-H3では複数の生成器に分かれていた4モードを、単一のTransformerで扱うモデルとして説明している。性能比較は作者による評価報告であり、独立評価としては確認していない。

## 収録ファイル

- 作者の公式READMEはComfyUI用の単一ファイル重みと4つのワークフローJSONを案内している。対象のHugging Face配布ページ本文を取得できなかったため、実際のファイル一覧と各ファイルのサイズは未確認。

## 実行条件

- ComfyUIで使う配布物として案内されている。ComfyUI版の最低バージョン、依存ノード、量子化形式ごとのハードウェア要件は確認できた公式READMEに記載がなく、特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者の公式READMEが案内するComfyUIガイドとスターターワークフローを参照。対象配布ページを取得できなかったため、ワークフロー名と具体的な読み込み手順は未確認。

## 変更履歴

- 2026-12-25: 初回登録
