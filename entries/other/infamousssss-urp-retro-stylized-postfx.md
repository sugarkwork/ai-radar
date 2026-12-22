---
name: "URP Retro Stylized PostFX"
genre: "other"
url: "https://github.com/infamousssss/urp-retro-stylized-postfx"
repo: "infamousssss/urp-retro-stylized-postfx"
license: "MIT"
stars: 8
language: "C#"
created: "2026-12-13"
updated: "2026-12-17"
forks: 0
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 4096
archived: false
flags: ["unverified"]
risk_notes: "READMEではDeferred renderingは正式なベンチマーク未実施とされている。日本語対応の記載は確認できず不明。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2135027259677491591"]
fetched_at: "2026-12-21T20:20:17.735804+00:00"
---

# URP Retro Stylized PostFX

## 出来ること

- 公式READMEによると、Unity 6 / URP 17以降のRender Graph向けポストプロセスパッケージ。深度・法線による描画をピクセル化前に行い、輪郭を保つピクセル化、Oklab色量子化、ピクセル整列Bayer 4×4ディザリングを順に適用する。各段階を個別に切り替えられ、内蔵パレットの選択、最大64色のカスタムパレット、Lospec形式などからのインポート、Scene ViewまたはMain Cameraからの色抽出に対応するとREADMEに記載されている。

## 目的・背景

- ピクセル化したシーンでも深度・法線由来の輪郭を保ち、レトロ風の色数削減とディザリングを加える用途として説明されている。輪郭描画はBeforeRenderingPostProcessing、ピクセル化とパレット処理はAfterRenderingPostProcessingで実行し、Tone MappingやBloomが量子化後の色に影響しない順序にする、とREADMEは説明している。これらの効果はREADMEの説明であり、独立した実測結果ではない。

## 依存関係

- READMEでは外部依存なしと説明。必要条件はUnity 6000.0以降（Unity 6）、URP 17.0以降、Render Graph有効。

## 実行条件

- URP 17以降のForward / Forward+ Render Graph向け。Deferred renderingは正式なベンチマーク未実施とREADMEに記載。カスタムsurfaceまたはfoliage shaderで輪郭を得るには、URPのDepthOnlyおよびDepthNormals passが必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Package Managerを開き、「+」→「Add package from git URL...」を選んで `https://github.com/infamousssss/urp-retro-stylized-postfx.git` を追加する。次に `Tools > Retro Stylized PostFX > Setup Active URP Renderer & Camera` を実行し、Main Camera上のRetroStylizedPostFXControllerまたは `Tools > Retro Stylized PostFX > Control Panel` で設定する。

## 変更履歴

- 2026-12-22: 初回登録
