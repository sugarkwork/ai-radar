---
name: "Qwen-SVG"
genre: "other"
url: "https://github.com/QwenLM/Qwen-SVG"
repo: "QwenLM/Qwen-SVG"
license: "unknown"
language: "unknown"
archived: false
flags: ["unverified"]
risk_notes: "READMEではライセンスとモデルの実行条件が確認できません。掲載されたサンプル手順はSVGをブラウザーで開くもので、モデルによる生成手順や実用性は確認できていません。 GitHub APIでライセンスを確認できていません。"
stars: 1784
forks: 63
open_issues: 0
size_kb: 496101
created: "2026-12-08"
updated: "2026-12-11"
commits_30d: 18
commits_90d: 18
commit_cadence: "weekly"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/Alibaba_Qwen/status/2130971078004724007"]
fetched_at: "2026-12-11T05:41:49.463762+00:00"
---

# Qwen-SVG

## 出来ること

- READMEによると、Qwen-SVGは画像・動画・言語・音声をコードで表現する構想です。画像や動画はSVGの`<path>`、グラデーション、`<animateTransform>`などで表現し、テキストは`<text>`または文字の`<path>`で表現します。音声は`<cosine>`係数と`<band>`の情報をJavaScriptデコーダーで波形に再構成すると説明されています。これらはREADMEに記載された機能説明で、独立した動作確認ではありません。

## 目的・背景

- READMEは、画像や音声の信号表現が暗黙的で解釈しにくいという課題に対し、視覚・言語・音声を明示的で編集可能なコード表現に統一する提案として説明しています。README自身も、SVGの表現力には限界があり現実世界の複雑さを完全には捉えられない初期の試みとしています。

## 依存関係

- READMEでは、サンプルSVGの描画にブラウザーを使い、音声再構成にJavaScriptデコーダーを使うと説明されています。モデル実行に必要な依存関係はREADMEから確認できません。

## 実行条件

- READMEに記載されたサンプル確認方法は、配布されているSVGファイルをダウンロードしてブラウザーで開くことです。音声の自動再生がブラウザーにブロックされた場合は、シーンをクリックして再生するよう案内されています。モデル自体の実行条件は確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、サンプルのSVGソースをダウンロードしてブラウザーで開きます。音声が自動再生されない場合はシーンをクリックします。この手順はサンプルの閲覧方法であり、モデルによる生成手順ではありません。

## 変更履歴

- 2026-12-11: 初回登録
