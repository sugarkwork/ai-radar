---
name: "Procedural Toolkit"
genre: "other"
url: "https://github.com/Syomus/ProceduralToolkit"
flags: ["unverified"]
risk_notes: "投稿にあるshader distance functionsと、テクスチャ上で進捗を表示する迷路生成は、確認できたREADMEの範囲では記載を確認できない。READMEの抜粋はstraight skeletonの説明途中で終わっているため、これらを否定する根拠にはならない。"
repo: "Syomus/ProceduralToolkit"
stars: 2935
forks: 240
open_issues: 14
size_kb: 772936
language: "C#"
created: "2014-10-12"
updated: "2026-11-23"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 9
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2122698775592423825"]
fetched_at: "2026-12-23T02:02:22.503862+00:00"
---

# Procedural Toolkit

## 出来ること

- 公式READMEは、Unity向けのプロシージャル生成ライブラリと説明している。メッシュ生成用のMeshDraftとCompoundMeshDraft、点サンプリングや幾何アルゴリズム、二状態ルールセット向けのセルオートマトン、設定とstrategyを入力に建物を生成するBuildingGeneratorが記載されている。投稿者はshader distance functionsや、進捗をテクスチャに表示する迷路生成も挙げているが、確認できたREADMEの範囲では記載を確認できない。

## 目的・背景

- 独自のプロシージャル生成システムを組み立てるためのUnity用ライブラリ。公式READMEはプログラミング用ツールキットであり、Editor supportは限定的と注意している。

## 依存関係

- 公式READMEのAssembly Definitions利用時の手順では、ProceduralToolkitを参照に追加する。Git packageで導入する場合はGitをインストールし、システムのPATHから利用できる状態にする。

## 実行条件

- 公式READMEはUnity 6.6以降を要求し、Windows、WebGL、Android、iOSでテストしたと記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順では、Unity Package ManagerからGit packageとして追加する。GitをPATHから利用可能にしたうえで、`https://github.com/Syomus/ProceduralToolkit.git#upm`を指定する。導入後はC#コードで`using ProceduralToolkit;`を追加して利用を始める。Assembly Definitionsを使う場合はProceduralToolkitへの参照も追加する。

## 変更履歴

- 2026-12-23: 初回登録
