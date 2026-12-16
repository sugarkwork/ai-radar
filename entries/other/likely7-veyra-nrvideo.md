---
name: "Veyra"
genre: "other"
url: "https://github.com/Likely7/Veyra-NRVideo"
repo: "Likely7/Veyra-NRVideo"
license: "GPL-3.0"
stars: 7220
language: "C++"
created: "2026-09-09"
updated: "2026-12-13"
forks: 551
open_issues: 208
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 151521
archived: false
flags: ["malicious", "unverified"]
risk_notes: "公式READMEのセキュリティ警告によると、veyra-nrv[.]comはVeyraを偽装し、同サイトからダウンロードした起動器にトロイの木馬が含まれていたとの報告がある。READMEは公式GitHub Releasesから取得し、実行前に同一ReleaseのSHA256SUMS.txtで照合するよう案内している。対象リポジトリ自体の悪意ある動作を示す根拠ではない。 READMEに記載された機能・対応範囲は作者側の説明で、独立した実機検証ではありません。利用前に公式Releaseの同梱SHA256SUMS.txtとダウンロードファイルのSHA-256を照合してください。READMEは偽装サイトから取得した起動器にトロイの木馬が含まれていたとの報告を掲載しています。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/GitTrend0x/status/2121762627445473534"]
fetched_at: "2026-12-16T18:47:05.441925+00:00"
---

# Veyra

## 出来ること

- 公式READMEでは、Windows上でローカル動画、キャプチャカード、PS5・Xbox・PCストリーミングの映像に対し、超解像、ノイズ除去、HDR、フレーム生成を行うリアルタイムGPU動画処理パイプラインと説明されています。NVIDIA・AMD対応の記載があります。これらはREADME上の機能説明で、ここでは独立検証していません。

## 目的・背景

- 動画、キャプチャカード、ゲームストリーミングの入力を共通のリアルタイム画質強化パイプラインに通す用途として紹介されています。READMEは、偽装サイトからのダウンロードに関する注意も掲載しています。

## 依存関係

- Qtと承認済みランタイムは同梱とREADMEに記載されています。GPUおよびキャプチャのドライバーは別途インストールが必要です。

## 実行条件

- Windows 11 x64およびDirectX 12が必要です。実際のハードウェア要件はバックエンドにより異なり、READMEによれば多くのローカルテストはRTX 5070で行われています。高解像度、複数段のノイズ除去、フレーム生成はGPU・VRAMの必要量を増やすとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式GitHub Releasesから、使用するGPU向けのSetup EXEまたはportable ZIPを取得します。
2. 実行または展開の前に、同じReleaseにあるSHA256SUMS.txtと取得ファイルのSHA-256を照合し、一致した場合に進みます。
3. Setupを実行するか、portable ZIPを新しい書き込み可能なフォルダーへ展開し、Veyra.exeを起動します。
4. 最初はエフェクトをオフにして映像と音声を確認し、その後エフェクトを個別に有効にします。

## 変更履歴

- 2026-12-16: 初回登録
