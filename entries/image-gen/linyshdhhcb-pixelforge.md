---
name: "PixelForge"
genre: "image-gen"
url: "https://github.com/linyshdhhcb/PixelForge"
flags: ["unverified"]
risk_notes: "受領したREADME本文が途中で切れているため、ローカル実行の具体的な依存関係・実行条件はこの資料から確認できない。ブラウザー生成にはOpenAI互換ChatサービスのAPIキーが必要と記載されているが、対応モデルや料金条件は不明。"
repo: "linyshdhhcb/PixelForge"
stars: 12
forks: 1
open_issues: 0
size_kb: 194313
language: "TypeScript"
created: "2026-12-03"
updated: "2027-01-01"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2139028885689995642"]
fetched_at: "2027-01-02T08:23:17.507932+00:00"
---

# PixelForge

## 出来ること

- 公式READMEによると、ピクセルアートの作成・編集、フレーム単位のアニメーション、タイルマップ、Godotシーン、VOX/GLB形式のボクセルモデル作成に対応する。ブラウザー版の生成では、OpenAI互換Chatサービスのモデルが描画コマンドを書き、PixelBoltがブラウザー内で1バッチあたり1〜4枚の静止PNGを描画する。ローカルワークスペースではボクセルモデルの回転表示、スライス確認、GLB・VOX・8方向ビューを含むZIPの取得ができるとREADMEに記載されている。

## 目的・背景

- READMEは、スプライトやアニメーションを描くピクセルアートエディター兼AIゲーム素材生成ツールとして説明している。ローカルワークスペースでは、ブリーフ、改訂、承認済み出力をまとめて扱う構成とされる。

## 依存関係

- ブラウザーでAI生成する場合、利用者がOpenAI互換ChatサービスのAPIキーを用意する必要がある。READMEには、ローカル生成ではChat/Codingモデルまたはサインイン済みのローカルACPエージェントを設定し、画像モデルは任意とある。ソース実行に必要な個別依存関係は受領したREADME範囲では確認できない。

## 実行条件

- APIキーなしでフリードローやサンプル素材の閲覧・ダウンロードができるとREADMEに記載されている。AI生成にはブラウザー版でOpenAI互換ChatサービスのAPIキーが必要。ローカル利用はWindowsアプリまたはセルフホストとして案内されているが、必要OS・バージョン・導入手順の詳細は受領したREADME範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 描画だけならホームページで「Free draw」を選び、透明な32×32キャンバスから開始する。ブラウザーで生成する場合はOpenAI互換ChatサービスのAPIキーを用意し、モデル設定後に生成する。ローカルの3Dボクセル素材は新しいワークスペースでLibraryを開き、「3D 体素 · 造物工坊」からモデルを選択する。

## 変更履歴

- 2027-01-02: 初回登録
