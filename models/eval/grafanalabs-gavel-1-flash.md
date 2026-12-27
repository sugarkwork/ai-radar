---
name: "Grafana Gavel-1 Flash"
genre: "eval"
url: "https://huggingface.co/grafanalabs/gavel-1-flash"
model: "grafanalabs/gavel-1-flash"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "公式モデルカードによると、学習・ベンチマークはほぼ英語のテキストセッションで行われている。日本語を含む他言語での性能は確認できない。確率は利用者のトラフィック向けに校正されておらず、失敗の見逃しや正常セッションの誤判定も報告されているため、単独の合否ゲートとして使わないよう案内されている。"
downloads: 443
likes: 15
created: "2026-11-25"
updated: "2026-12-18"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Romka2x/status/2131895387321725357"]
fetched_at: "2026-12-27T08:22:15.989740+00:00"
---

# Grafana Gavel-1 Flash

## 出来ること

- AIエージェントの会話・ツール呼び出し・結果を含むセッションを入力し、エージェントがユーザーの依頼を達成したかをfail／partial／passの各確率で採点する。文章を生成せず、セッション内に記録された証拠だけを判定する。

## 目的・背景

- エラーが発生しないままエージェントが依頼を誤って処理するケースを見つけ、レビュー対象セッションを選ぶ用途としてGrafana Labsが公開している。モデルカード掲載のベンチマーク値はGrafanaの合成セッションによる著者報告。利用者自身のラベル付きセッションで誤判定を確認し、閾値を選ぶ必要がある。

## 収録ファイル

- Hugging Faceの公式モデルリポジトリでモデルウェイトと推論用ファイルを配布。ライセンスはApache 2.0。

## 実行条件

- 公式モデルカードの例ではPython 3.12以降、CUDA GPU、24 GBのGPUメモリを要件としている。BF16でコンテキスト長32,768トークンを使う場合の必要メモリは約18 GiBと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードのPython例では、huggingface_hub.snapshot_downloadでモデルを取得し、リポジトリ内のsource/srcをPythonの検索パスに加えて推論パッケージを読み込み、セッション状態と質問をjudge.decide(request)へ渡す。モデルカードは、読み込まれる同梱Pythonコードを確認し、revisionをレビュー済みコミットに固定するよう案内している。

## 変更履歴

- 2026-12-27: 初回登録
