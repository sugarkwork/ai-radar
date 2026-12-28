---
name: "Earshot: speech to text that stays on your device"
genre: "article"
url: "https://robert.wittams.com/posts/earshot/"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "速度・精度は作者および同一プロジェクトREADMEの自己測定で、独立実測ではない。精度比較は28件のFLEURSクリップに限られ、実用環境での再現性は未確認。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/TiagerBao/status/2130806100647936169"]
fetched_at: "2026-12-28T07:35:27.837672+00:00"
---

# Earshot: speech to text that stays on your device

## テーマ

- Cohere Transcribe 2 NanoをONNXへ変換して4-bit量子化し、WebGPU対応ブラウザーで動かす音声文字起こしの実装記録。作者はマイク、メディア、別タブやウィンドウの音声を端末内で処理し、話者識別とScript／Timeline表示を加えたと説明している。

## 著者の主張

- 作者は、量子化でモデルのダウンロードサイズを約1.75 GBから約290 MBに削減し、M4 MacではWebGPUがWASMより約14倍速かったと報告。モデルカードの28クリップでのWERはFP32の17.76%に対し量子化版17.60%だったが、作者自身が差を28件での偶然と説明している。

## 裏取り・注意点

- 記事本文は手順の出典として採用。記事が示す具体策は、4-bit ONNX量子化、ORTのCPU側ディスパッチ負荷を避けるWGSLデコーダー、重みを外部データ化してWebAssembly heap経由のメモリ増加を避ける方法。作者のGitHub READMEには再構築コマンド、28クリップの精度確認、M4 Chromeでの段階別速度表がある。数値は作者の実装・測定に基づく報告で、独立検証済みとは扱わない。精度評価の範囲は28クリップに限られ、実用条件での再現性は未確認。

対応言語: Cohere Transcribe 2 Nanoの音声認識対象は英語、フランス語、ドイツ語、イタリア語、スペイン語、ポルトガル語、ギリシャ語、オランダ語、ポーランド語、中国語（普通話）、日本語、韓国語、ベトナム語、アラビア語。モデル資料上の対応であり、Earshotでの各言語の独立実用評価を示すものではない。（出典: https://github.com/cohere-ai/cohere-developer-experience/blob/main/fern/pages/models/transcribe.mdx）
日本語対応: Cohere Transcribe 2 Nanoの音声認識は日本語を含む14言語に対応するとCohere公式資料に記載。Earshot上での日本語精度や個別の動作は独立確認していない。（出典: https://github.com/cohere-ai/cohere-developer-experience/blob/main/fern/pages/models/transcribe.mdx）

## 出典

- 作者の記事と、記事内からリンクされた作者のリポジトリREADME。言語数と対象言語はCohere公式モデル資料で照合。

## 変更履歴

- 2026-12-28: 初回登録
