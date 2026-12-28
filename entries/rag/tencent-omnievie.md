---
name: "Tencent OmniEVIE"
genre: "rag"
url: "https://github.com/Tencent/OmniEVIE"
repo: "Tencent/OmniEVIE"
license: "unknown"
stars: 82
language: "Python"
created: "2026-11-24"
updated: "2026-12-01"
forks: 5
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 11
size_kb: 12243
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2125505345288339852"]
fetched_at: "2026-12-28T18:24:00.708358+00:00"
---

# Tencent OmniEVIE

## 出来ること

- READMEでは、OmniEVIE-4Bを用いたテキスト、画像、視覚文書、動画、Agent／Tool／GUI／Memory向けのマルチモーダル検索を説明しています。Fullモードと圧縮モードを備え、検索結果から文書ページ上の位置や動画の時間範囲を得られるとしています。これらの機能・性能説明はリポジトリ作者による記述で、独立した実測としては確認していません。

## 目的・背景

- 文書の表、図表、ページをまたぐ記述や長尺動画内の該当箇所など、検索結果の根拠位置も扱うマルチモーダル検索モデルとして紹介されています。READMEは4.54Bパラメータ、Qwen3.5 backboneと説明しています。

## 依存関係

- README記載の導入コマンドは `pip install -e ".[test]"`（core packageとpytest）と `pip install -e ".[eval]"`（評価スクリプト用のpyarrowを追加）です。さらに `flash-attn>=2.7.0` が必要と記載されています。動作確認環境としてtorch 2.7.1、transformers 5.13–5.17、flash-attn 2.8.1が挙げられています。

## 実行条件

- READMEのQuick StartではPython APIからモデルを `device="cuda"` で読み込み、文書をエンコードして `ThreeStageIndex` に追加・保存する例を示しています。モデル重みは `tencent/OmniEVIE-4B` として案内されています。CPU検索の性能値もREADMEに記載されていますが、実行環境を含む独立検証はしていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```bash
git clone https://github.com/Tencent/OmniEVIE.git
cd OmniEVIE
pip install -e ".[test]"
```
READMEのPython例では `from omnievie import OmniEVIE, QueryGate, ThreeStageIndex` を読み込み、`OmniEVIE.from_pretrained("tencent/OmniEVIE-4B", device="cuda")` でモデルをロードします。各ファイルを `model.encode_document(path)` でベクトル化し、`index.add(path, vectors, modality)` で索引に追加して `index.save("index.pt")` で保存します。

## 変更履歴

- 2026-12-28: 初回登録
