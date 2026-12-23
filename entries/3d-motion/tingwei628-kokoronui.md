---
name: "KokoroNui"
genre: "3d-motion"
url: "https://github.com/tingwei628/KokoroNui"
repo: "tingwei628/KokoroNui"
license: "MIT"
stars: 9
language: "C#"
created: "2026-12-19"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 19
size_kb: 411
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2135797598891987322"]
fetched_at: "2026-12-23T18:47:00.026892+00:00"
---

# KokoroNui

## 出来ること

- READMEによると、Webデモでアニメーションを選んで再生し、スライダーでポーズを調整できる。キャンバスのドラッグでパン、スクロールでズームでき、対応モデルではカメラ顔追跡を試せる。Open modelから独自のINP1パペットを読み込める。

## 目的・背景

- ポートレートのランドマークに基づいてレイヤーを分け、動きで見える領域を別途塗るパペット制作を支援する。READMEでは、独自ポートレートからKokoroNuiを使って新しいパペットを作る場合に、ランドマークやレイヤー配置、切り抜き経路、補色、リグ、アニメーションクリップを作品に合わせて調整する流れを説明している。

## 依存関係

- ローカル利用では、KokoroNuiと同じ階層にPaperDoll.WebGLのチェックアウトが必要。READMEはInochi Creator 0.8をINP1互換エディターの例として挙げている。

## 実行条件

- .NET 10と兄弟ディレクトリに置いたPaperDoll.WebGLがビルド条件。READMEにはChromeでローカルビューアーを開く手順があるが、添付資料ではURLが省略されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Webデモではアニメーションを選んでPlayを押し、スライダーでポーズを調整する。顔追跡はStart cameraを押してブラウザーのカメラ許可に応答する（対応モデルが必要）。独自モデルはOpen modelからINP1パペットを読み込む。ローカルではPaperDoll.WebGLを隣にチェックアウトして同リポジトリのscripts/webgl.ps1を実行し、KokoroNuiルートで `dotnet run --project src/KokoroNui.Cli --no-launch-profile -- probe artifacts/probe.inp` と `dotnet run --project src/KokoroNui.Cli --no-launch-profile -- serve artifacts/probe.inp` を実行する。独自ポートレートから作る場合はREADMEが挙げるCLI用ファイルを作品に合わせて変更し、`build ORIGINAL.png DIR` を実行する。生成後にfilled/レイヤーを編集した場合は `update DIR` で編集を保持する。

## 変更履歴

- 2026-12-23: 初回登録
