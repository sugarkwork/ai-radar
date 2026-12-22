---
name: "ComfyUI で監督ごとの撮り方を試す Director Storyboard ノードの解説"
genre: "article"
url: "https://vfx-desk.com/articles/yt-xw1c7vjukgm"
published: "2026-11-13"
flags: ["unverified"]
risk_notes: "unverified。記事にある実行時間・出力例は独立に再現確認していない。実用性と再現性は利用環境や接続するモデルに依存し、未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/VFXDESK/status/2122480622363193607"]
fetched_at: "2026-12-22T10:16:03.336349+00:00"
---

# ComfyUI で監督ごとの撮り方を試す Director Storyboard ノードの解説

## テーマ

- Tao of AI の解説動画と ComfyUI-ShotWorkspace の資料をもとに、手元の LLM で短い話をショット計画にし、ComfyUI で確認・編集して動画生成ワークフローへ渡す手順を紹介する記事。対象は記事そのもの。記事内では Pika H3 Flex を使う動画生成例も扱う。

## 著者の主張

- 記事によると、Director Storyboard に手元の OpenAI 互換 LLM を接続し、話と監督風の手引きを読み込ませて Plan shots を実行する。計画を確認して Shot Workspace に適用し、画像素材を解析・選択してショット説明や動画プロンプトを整え、接続済みの生成ワークフローへ渡す。動画では31語の話から5ショットの計画まで25.1秒だったと紹介されているが、これは投稿者の例で独立実測ではない。

## 裏取り・注意点

- 公式リポジトリの README は、Director Storyboard が任意の追加ノードであること、OpenAI 互換の文章モデルを設定して計画を作り、確認後に適用する流れ、Python 3.10以上の条件、ComfyUI環境への導入手順を記載している。適用すると接続先ワークスペースのショットが置き換わるため、README は保存を促している。LLMサーバー、動画生成側のノードとモデル重みは別途必要。公式の手引き資料は、監督プロフィールが作者による解釈であり公式監督資料ではないこと、評価で会話品質や作風認識の安定した向上は確認できず、事実を作る出力もあるため人の確認が必要と説明する。記事と資料の手順・仕様は確認したが、実行結果は再現確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://vfx-desk.com/articles/yt-xw1c7vjukgm
公式 README: https://github.com/ai2764/ComfyUI-ShotWorkspace
公式監督手引き資料: https://github.com/ai2764/ComfyUI-ShotWorkspace/blob/main/docs/DIRECTOR_SKILLS.md

## 変更履歴

- 2026-12-22: 初回登録
