---
name: "Simple Bevel"
genre: "other"
url: "https://github.com/IuriiKruglov/SimpleBevel"
repo: "IuriiKruglov/SimpleBevel"
license: "GPL-3.0"
stars: 7
language: "Python"
created: "2026-12-25"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 34603
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/CY160909/status/2136987677379735687"]
fetched_at: "2026-12-27T09:30:49.539369+00:00"
---

# Simple Bevel

## 出来ること

- 公式READMEによると、メッシュを変更せずシェーダーでベベルを表現し、エッジごとの幅設定、部品の接触線に沿った面取り、厚みのないシートの開放エッジ処理ができます。CyclesとEeveeに対応すると記載されています。法線をベイクし、材質ごとの32-bit float画像と16-bit TIFFコピーを保存する機能も説明されています。これらはREADME上の機能説明であり、独立した実機検証結果ではありません。

## 目的・背景

- READMEは、Blender標準Bevelノードについて、同一オブジェクト内の部品が一緒に処理されること、背後の面が表面に影響すること、幅をエッジごとに設定しにくいこと、厚みのない面の開放エッジを扱えないことなどを課題として挙げています。Simple Bevelはこれらに対処する目的で作られたと説明されています。

## 依存関係

- READMEでは、アドオンの導入対象としてBlender 3.6 LTSから5.3まで、描画対応としてCyclesとEeveeを挙げています。ベイク機能はCyclesを使うと記載されています。追加の外部依存関係はREADMEの提示範囲では確認できません。

## 実行条件

- README記載の対応バージョンはBlender 3.6 LTS～5.3です。Blender 4.2以降はPreferences → Add-onsからInstall from Disk、3.6～4.1はInstallでZIPを指定して有効化します。アドオンは3D ViewportのNパネル内に表示されると説明されています。実環境での動作は未検証です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: GitHubのlatest releaseから simple_bevel-1.3.0.zip を取得し、展開せずBlender Preferences → Add-onsでインストールして有効化します。オブジェクトを選択してBevel Modeを押し、必要ならEdit Modeでエッジを選択してWidthを調整します。ベイクする場合は解像度を設定してBake Normalsを押します。ベイク対象にはUVマップと材質が必要で、READMEによるとベイクにはCyclesを使います。

## 変更履歴

- 2026-12-27: 初回登録
