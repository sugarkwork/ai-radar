---
name: "Colab RVC Singing"
genre: "tts-audio"
url: "https://github.com/x-half/colab-rvc-singing"
flags: ["unverified"]
risk_notes: "「棚録感」などの品質表現や実行時間はREADME上の作者の説明で、独立した実測・再現確認は未実施。利用者が用意するRVCモデル、音声、Colab環境の条件による結果の差も未確認。 GitHub APIでライセンスを確認できていません。"
repo: "x-half/colab-rvc-singing"
stars: 44
forks: 14
open_issues: 0
size_kb: 22
language: "Jupyter Notebook"
created: "2026-12-12"
updated: "2026-12-12"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2137790971702079606"]
fetched_at: "2027-01-01T11:59:50.213916+00:00"
---

# Colab RVC Singing

## 出来ること

- 作者のREADMEによると、UVRによる導唱の分離・残響除去・副歌の重なり除去、RMVPEを使った音高測定と自動定調、Applio RVC v2による歌唱音色変換を行い、WAVの歌声と任意のMP3伴奏試聴を出力する構成。音色モデル、曲、処理区間は設定から指定する。

## 目的・背景

- READMEは、導唱の副歌での破音、音程を一律に上げることによる高音の問題、話声モデル利用時の気声、再サンプリングによるテンポずれを対処対象として挙げている。これらの問題解消や出力品質は作者の説明であり、独立検証済みとは確認できない。

## 依存関係

- READMEに記載された構成要素は、Google Colab GPU、Applio RVC v2、UVR-MDX-NET-Voc_FT、UVR-DeEcho-DeReverb、5_HP-Karaoke-UVR、RMVPE、soxr_vhq、faiss。READMEには各依存物のバージョンやライセンス条件の一覧は記載されていない。

## 実行条件

- READMEはColabランタイムをT4 GPUに設定する手順を示し、Google DriveにRVCモデルの.pth/.indexと入力音声を置く構成を説明している。作者の説明では処理時間は約2〜4分。必要なGoogleアカウント条件、Colabの利用枠・制限、各依存物のバージョンはREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Google Driveに /content/drive/MyDrive/rvc_singing/ を作成し、利用権限のあるRVCモデルの.pth/.indexと入力音声を置く。2. READMEのOpen In Colabリンクからノートブックを開き、ランタイムをT4 GPUにする。3. Cell 2のCONFIGでVOICE_ID、MODEL_PTH、MODEL_INDEX、TARGET_F0_HZなどを設定し、Run allを実行する。出力先はREADME記載では MyDrive/rvc_singing/outputs/。

## 変更履歴

- 2027-01-01: 初回登録
