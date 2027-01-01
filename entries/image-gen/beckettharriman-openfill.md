---
name: "OpenFill"
genre: "image-gen"
url: "https://github.com/beckettharriman/openfill"
repo: "beckettharriman/openfill"
license: "Apache-2.0"
stars: 457
language: "Python"
created: "2026-10-14"
updated: "2026-12-21"
forks: 35
open_issues: 14
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 100
size_kb: 40879
archived: false
flags: ["unverified"]
risk_notes: "READMEはベータ版と説明している。GPU・エディター・モデルの組み合わせで利用条件が異なる。AMDの対応は新しく、READMEではRX 7800 XTのユーザー報告として記載されている。モデルごとのライセンス条件も異なる。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2126277362153082934"]
fetched_at: "2027-01-01T08:58:45.829401+00:00"
---

# OpenFill

## 出来ること

- PhotoCraftおよびGIMP 3上で、選択範囲への生成塗りつぶし、オブジェクト削除、生成拡張、テキストからの画像作成、背景除去、アップスケールを行う。READMEでは、結果は新規レイヤーに置かれ、既存レイヤーを直接塗り替えないと説明している。

## 目的・背景

- 作者は、GIMPへ移行した後もAI画像編集を使う作業を続けられるようにOpenFillを作ったと説明している。PhotoCraftにも対応し、ComfyUIをエディターと連携してローカルで動かす設計。

## 依存関係

- ComfyUIと用途に応じたモデルが必要。READMEの導入例ではLaMaとDreamShaper 8 Inpaintingをモデルマネージャーから取得する。OpenFillにはモデルが同梱されない。PhotoCraftではPhotoCraft用Pythonの再利用またはPythonの導入手順が示されている。

## 実行条件

- READMEでは、Windows 10/11またはLinuxとNVIDIA GPU、またはAMD Radeon RX 7000以降を案内し、最良のモデルにはVRAM 8 GBを推奨している。Apple Silicon Macは対応案内があり、GIMPプラグインはmacOSでも動作すると記載。PhotoCraft対応版は0.12〜0.23、GIMPプラグインはGIMP 3.2向け。READMEはベータ版とし、AMDについては対応が新しく、RX 7800 XTでの動作をユーザー報告として区別している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象エディター用のZIPをGitHub Releasesから取得して展開し、同梱インストーラーを実行する。PhotoCraftではOpenFillパネルを開き、必要ならComfyUIを設定してモデルマネージャーからLaMaとDreamShaper 8 Inpaintingを取得する。GIMPでは再起動後に「Filters > OpenFill > Generative Fill...」を開き、同様にComfyUIとモデルを設定する。

## 変更履歴

- 2027-01-01: 初回登録
