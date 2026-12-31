---
name: "MiniMax H3 派生 Singularity V3"
genre: "article"
url: "https://vfx-desk.com/articles/minimax-h3-singularity-v3"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "モデル作者による6組の比較評価はAI採点で、標本数も限られる。一般的な性能を示す独立評価ではない。モデル重みの利用・再配布にはMiniMax H3 Community Licenseの地域・用途制限が適用されるが、記事では個別条件の詳細までは確認していない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/VFXDESK/status/2138084829816369277"]
fetched_at: "2026-12-31T08:47:08.514957+00:00"
---

# MiniMax H3 派生 Singularity V3

## テーマ

- MiniMax H3のRef2VAを基にした動画生成モデルSingularity V3の記事。モデルの概要、配布重み、比較作例、ComfyUIでの利用手順とプロンプト作成の案内を扱う。

## 著者の主張

- 記事は、参照画像・参照音声を使う生成や、格闘、カメラ移動、複数カット、台詞のある場面への利用を紹介している。モデル作者の説明では、動き・画・音声参照などを調整した版。作者による6組の比較では、AI採点の総合平均がRef2VA 3.06、V3 3.22と報告されている。

## 裏取り・注意点

- 配布元のモデルカードには、ComfyUIのMiniMax-H3 Ref2VA対応ワークフローでモデルを読み込み、プロンプト・参照画像・参照音声を接続し、プロンプト内の参照番号を一致させる手順がある。単一カットでは動作とカメラ移動を続けて記述し、複数カットでは時間順に記述する案内も確認できる。これは配布元の記載内容であり、独立した実機検証ではない。記事は参照画像との一致や時間方向の安定性でベースラインが高い評価だった点、比較作例の一部にプロンプト不整合がある点も記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://vfx-desk.com/articles/minimax-h3-singularity-v3
配布元モデルカード・README: https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3

## 変更履歴

- 2026-12-31: 初回登録
