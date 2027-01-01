---
name: "Los Setto"
genre: "3d-motion"
url: "https://github.com/Hebe007/LosSetto"
repo: "Hebe007/LosSetto"
license: "MIT"
stars: 60
language: "C++"
created: "2026-12-25"
updated: "2026-12-31"
forks: 1
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 927
archived: false
flags: ["unverified"]
risk_notes: "開発中で現状有姿の提供とされ、他のPCでのテストは少ないとREADMEに記載されています。GTA V Legacyは未テスト、Microsoft Store/Game Pass版は非対応です。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2137715233829630456"]
fetched_at: "2027-01-01T06:16:37.806141+00:00"
---

# Los Setto

## 出来ること

- Assetto Corsaの物理演算とフォースフィードバックを使い、GTA Vのマップを走行するMODです。GTA V側には車両と周囲の交通、歩行者、警察などを表示し、GTAのスクリプトがGTA車両をAssetto Corsa側の車両に追従させます。READMEは、オフロード走行、交通・歩行者・警察との衝突、レース、ドリフト、警察追跡、燃料や修理などを機能として挙げています。

## 目的・背景

- Assetto Corsaの物理・フォースフィードバックと車両を、GTA Vのロスサントスや交通と組み合わせるプロジェクトです。READMEによると、GTA VのファイルからプレイヤーのPC上で不可視のコースを構築し、Assetto Corsaがそのコース上の車両をシミュレーションします。

## 依存関係

- GTA V Enhanced、Script Hook V、Assetto Corsa、Content Manager、Custom Shaders Patchが必要です。導入時にCodeWalkerが取得され、GTA Vのファイルを読み取ってコースを構築します。

## 実行条件

- Windows 10/11。GTA V EnhancedはSteam、Epic Games StoreまたはRockstar Games Launcher版が対象です。GTA V Legacyは未テスト、Microsoft Store/Game Pass版はScript Hook Vのため非対応とREADMEにあります。GTA VとAssetto Corsaを同時に実行できるPC、コース用の約10 GBの空き容量が必要です。コース構築時は最大21 GBのメモリを使用し、16 GB環境ではWindowsのページファイルで補えるものの遅くなると説明されています。GTA VではBattlEyeを無効にする必要があり、MODの読み込みはストーリーモードのみです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesから最新のGtaAcLink.zipを取得して展開します。READMEは緑色のCodeボタンやSource code ZIPは完成したMODではないと案内しています。
2. GTA VとAssetto Corsaを終了し、setup.batを実行します。ゲームの検出または指定後、GTAスクリプトとAssetto Corsaアプリを導入し、GTA Vのファイルから不可視コースを構築します。
3. Content Managerでトラックgta_ls、レイアウトlite、任意の車両を選んでPracticeを開始します。Assetto Corsaはウィンドウまたはボーダーレスで起動します。
4. Assetto Corsaのアプリ一覧からGTA Linkを開き、GTA Vのストーリーモードを開始してF8を押します。

## 変更履歴

- 2027-01-01: 初回登録
