---
name: "LÖVR"
genre: "other"
url: "https://github.com/bjornbytes/lovr"
repo: "bjornbytes/lovr"
stars: 2641
forks: 180
open_issues: 21
size_kb: 17632
language: "C"
created: "2016-07-03"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 85
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122623278627824025"]
fetched_at: "2026-12-22T20:07:53.503774+00:00"
---

# LÖVR

## 出来ること

- Luaで3DゲームやVR体験を作るためのフレームワーク。READMEは、物理演算、空間化音声、アセット読み込み、GPU計算シェーダー、OpenXR対応ヘッドセット、キーボード・マウスによるVRシミュレーターを機能として挙げています。これらはREADMEの説明であり、ここで独立した実機検証はしていません。

## 目的・背景

- READMEでは、少ないLuaコードでシンプルなシーンを作れる、クロスプラットフォームの3Dゲーム・VR開発用フレームワークと説明されています。

## 依存関係

- READMEは実装にC11とLuaJITを使うと説明し、物理演算にJoltPhysics、音声空間化にSteamAudioを挙げています。利用者側で必要な追加依存関係はREADMEの記載からは特定できません。

## 実行条件

- READMEによるとWindows、macOS、Linux、Androidで動作し、OpenXR対応ヘッドセットをサポートします。ヘッドセットなしではキーボード・マウスのVRシミュレーターを利用できます。実行方法として、実行ファイルを取得し、`main.lua`を作成して実行ファイルへドラッグする手順が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のダウンロード先 `https://lovr.org/downloads` から実行ファイルを取得する。
2. `main.lua`を作成し、たとえば次のコードを書く。

```lua
function lovr.draw(pass)
  pass:text('Hello World!', 0, 1.7, -3, .5)
end
```

3. `main.lua`を実行ファイルへドラッグする。

手順とコードは公式READMEに掲載されたもので、ここでは実行確認していません。

## 変更履歴

- 2026-12-22: 初回登録
