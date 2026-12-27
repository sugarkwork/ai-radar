---
name: "ComfyUI-H3-Hourglass"
genre: "video-gen"
url: "https://github.com/alisson-anjos/ComfyUI-H3-Hourglass"
repo: "alisson-anjos/ComfyUI-H3-Hourglass"
license: "GPL-3.0"
stars: 4
language: "Python"
created: "2026-12-25"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 9407
archived: false
flags: ["unverified"]
risk_notes: "速度値はREADME掲載のRTX 5090での各1回の測定で、サンプリング時間のみ。テキストエンコード、モデル読み込み、VAEデコードは含まれない。READMEは細部がネイティブH3より柔らかく、約30pxの顔・速い動き・小さい文字で品質が低下すると説明している。効果の独立再現性は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/sep_is_heim/status/2137009578122563636"]
fetched_at: "2026-12-27T06:19:11.965686+00:00"
---

# ComfyUI-H3-Hourglass

## 出来ること

- MiniMax-H3の中間Transformerブロックで2×2のトークン群を統合し、終盤で分割してネイティブ解像度に戻すComfyUIノード。READMEでは顔の位置を推定し、顔がありそうな領域の一部をネイティブトークンのまま処理すると説明している。作者のREADME掲載測定では、RTX 5090・2048×1152・124フレーム・6ステップのサンプリングが151.1秒から81.5秒（1.85倍）。同じ条件の測定は各1回で、サンプリング以外の時間は含まれない。

## 目的・背景

- 高解像度動画ではトークン数が増え、attentionの計算負荷が高くなるため、中間ブロックの処理トークン数を減らす設計。READMEによると、顔保護設定20では中間部の動画トークン数を2.5分の1、0では4分の1にする。出力はネイティブH3と同一ではなく、同じseedでも人物・物体・細部が変わりうる。細部の柔らかさ、約30pxの顔、速い動き、小さい文字が既知の弱点として挙げられている。

## 依存関係

- ComfyUIのMiniMax-H3対応版が必要。READMEでテスト済みとされるComfyUIは0.49.0。作者は追加インストールは不要としている。テスト用コマンドはpytestとComfyUIのPythonパスを使う。

## 実行条件

- 幅と高さはそれぞれ64の倍数が必要（例：2048×1152）。動画デノイズマスクは非対応。MiniMax-H3 ControlNetノードとの併用は未テスト。Block Sparse Attentionを使う場合はHourglassより前に配置する。README掲載の推奨値はfirst_blocks/last_blocks=4/16、face_percent=20（人物がいない場合は0）、Sampler=lcm、CFG=1。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `ComfyUI/custom_nodes` に移動して `git clone https://github.com/alisson-anjos/ComfyUI-H3-Hourglass` を実行し、ComfyUIを再起動する。2. `example_workflows/h3_hourglass_2k_turbo.json` を開くかComfyUIへドラッグする。3. 必要なモデルファイルを選び、プロンプトを入力して実行する。既存ワークフローへ追加する場合は、すべてのLoRAの後、guiderの直前に配置する。

## 変更履歴

- 2026-12-27: 初回登録
