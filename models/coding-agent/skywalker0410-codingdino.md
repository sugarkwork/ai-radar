---
name: "CodingDINO"
genre: "coding-agent"
url: "https://huggingface.co/Skywalker0410/CodingDINO"
model: "Skywalker0410/CodingDINO"
license: "apache-2.0"
downloads: 914
likes: 5
created: "2026-11-30"
updated: "2026-12-05"
flags: ["unverified"]
risk_notes: "必要なGPUメモリ量と自然言語の対応範囲は一次資料で確認できませんでした。READMEはApache-2.0を案内していますが、同梱サードパーティ部品には個別の著作権・ライセンスが適用されるため、利用前に確認してください。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131350789016760597"]
fetched_at: "2026-12-27T18:15:39Z"
---

# CodingDINO

## 出来ること

- 画像や動画を入力し、SVG、HTML、Three.js、Blenderプログラムなどの実行可能な視覚コードを生成するモデルと推論ハーネスです。公式READMEによると、ハーネス利用時はレンダリング結果や実行診断を参照してコードを修正でき、CodingDINO-Singleは同じ重みで一度に生成します。出力形式にはSVGのresult.svg、HTMLのindex.html、Blenderのscene.pyなどがあります。

## 目的・背景

- 作者らは、画像・動画の外観、形状、時間変化を実行可能なプログラムで表す視覚表現として説明しています。学習では生成コードを実行してレンダリングし、実行の成否と入力との視覚的一貫性などを報酬に使うとしています。ベンチマーク順位と単一パス版の品質保持率は作者らの報告で、独立実測ではありません。

## 収録ファイル

- 指定されたHugging FaceページでCodingDINOのモデル配布を確認しました。作者の公式GitHubリポジトリには推論ハーネス、設定、例、開発者向けガイドがあります。

## 実行条件

- 公式READMEでは、モデルサーバーに対応するvLLM GPU環境、エージェントにLinux、Python 3.12以降、OpenHands、Gym runtime、選択タスク用レンダラーが必要とされています。モデルサーバーとエージェントは別環境で実行できます。BlenderではBlender 5.0.1 jailを設定します。必要GPUメモリ量は記載を確認できませんでした。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順では、ローカルのコードと対応チェックポイント・tokenizerを用意し、外部vLLMエンドポイントを起動して推論クライアントから接続します。入力画像または動画、タスク形式、エンドポイント、モデル名、出力先を指定します。単一入力の例と、sample_id・input_path・taskを含むJSONLでのバッチ推論例が掲載されています。

## 変更履歴

- 2026-12-27: 初回登録
