---
name: "TTB: Test-time Baking for Efficient Rendering of Decoder-only View Synthesis Models"
genre: "article"
url: "https://test-time-baking.github.io/"
published: "2026-11-12"
flags: ["unverified"]
risk_notes: "記事に記載された手法と性能報告は独立に再現・実測していません。実用性と再現性は未確認です。"
type: "article"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/Machinedelusion/status/2121728128167084090"]
fetched_at: "2026-12-16T15:22:31.901035+00:00"
---

# TTB: Test-time Baking for Efficient Rendering of Decoder-only View Synthesis Models

## テーマ

- Test-Time Baking（TTB）は、明示的な3D表現を構築せずに新規視点画像を生成する、デコーダ型大規模視点合成モデルの推論手法です。

## 著者の主張

- 記事では、シーン情報を交差視点注意から固定サイズのMLPへ焼き込み、レンダリング時にKV-cacheを使わずに済むと説明しています。著者らは、960pの評価で入力視点数が16、32、64のいずれでも23 fpsを達成し、KV-cache方式に対し最大23倍の描画速度を報告しています。これらは著者らの報告であり、独立した実測ではありません。

## 裏取り・注意点

- 記事が説明する方法では、再構成時に交差視点注意を実行し、その出力をMLPの学習目標とします。コンテキスト画像ごとに、MLP入力用のカメラ姿勢のみのトークンと、注意出力の目標に使う画像内容付きトークンを分けます。学習後はKV-cacheを破棄して、焼き込んだMLPで新規視点を描画します。記事はデモについて、16～128枚の写真または短い動画を入力し、π³で姿勢を推定してTTBでシーンを処理すると説明しています。デモや手順の実用性、再現性は独立に確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクト記事（手法の説明・著者らの評価報告）: https://test-time-baking.github.io/\n論文の公開日確認: https://arxiv.org/abs/2611.17331

## 変更履歴

- 2026-12-16: 初回登録
