---
name: "UzToolbox"
genre: "other"
url: "https://github.com/uzmigames/uztoolbox"
flags: ["unverified"]
risk_notes: "公開リリースはまだなく、README記載の手順ではソースからビルドする。処理時間の数値は作者が2026-12-27に記載した測定値で、独立検証ではない。"
repo: "uzmigames/uztoolbox"
stars: 13
forks: 1
open_issues: 0
size_kb: 13484
language: "C++"
created: "2026-12-23"
updated: "2027-01-01"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2137775628300558400"]
fetched_at: "2027-01-01T03:50:09.528486+00:00"
---

# UzToolbox

## 出来ること

- スカルプトからゲーム用モデルを作るため、メッシュの検証・修復、UV作成と検査、16-bitマップのベイク、LOD生成、ヘアカード作成、スケルトン処理を行うコマンドラインツール。READMEにはFBXの読み書き、`.blend`の読み書き（Blenderなし）、GLBの書き出しにも対応すると記載されている。各処理は計測レポートを返し、入力元を変更せず新しい出力先へ結果を書くと説明されている。

## 目的・背景

- READMEによると、同プロジェクトではAIエージェントが作るクリーチャーのメッシュ状態を数値で判定できるよう、各工程で計測結果を出すツールとして開発された。READMEには`validate`、`uv-islands`、`bake`、`geometry.simplify`の実行例と結果が掲載されている。UV重なり探索が上限で停止した例では結果が証明されていないと説明され、候補数上限を増やして再実行した例も示されている。性能値はREADME記載の作者測定である。

## 依存関係

- Windows向けのビルドにはVisual Studio 2022またはBuild ToolsのC++ workload、Windows SDK、CMake 3.24以上が必要とREADMEに記載。Linux向けビルドにはGCC 13以上、C++20、CMake 3.24以上が必要。`workbench`にはSDL 3.2以上とFontconfig、UzCatalogにはVulkan 1.3、SDL 3.2以上、Fontconfig、DirectX Shader Compilerが必要とされる。

## 実行条件

- README記載の対応環境はWindows x64とLinux x64（Ubuntu 24.04で試行）。ソースからビルドする必要があり、READMEには公開リリースがまだないとある。ビルド済みの本体は依存ソフト、Blender、GPUを必要としないと説明されている。Linuxの`workbench`はSDL 3.2以上とFontconfigを必要とし、UzCatalogはVulkan 1.3など別途記載の依存条件がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows PowerShellで公式README記載の例:
```powershell
git clone https://github.com/uzmigames/uztoolbox.git
cd uztoolbox
cmake -S . -B out/fbx -G "Visual Studio 17 2022" -A x64
cmake --build out/fbx --config Release --parallel
.\out\fbx\Release\UzAsset3D.exe --version
```
メッシュ検証、UV島の検査、ベイク、簡略化の例:
```powershell
UzAsset3D.exe validate low.glb
UzAsset3D.exe uv-islands low.glb
UzAsset3D.exe bake --low low.glb --high high.glb --output-dir maps --resolution 4096 --cage 0.012
UzAsset3D.exe op geometry.simplify --source input=low.glb --output-dir lod1 --ratio 0.5
```

## 変更履歴

- 2027-01-01: 初回登録
