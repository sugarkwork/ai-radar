---
name: "Yūgen's Terrain Authoring Toolkit"
genre: "other"
url: "https://github.com/ToumaKamijou/Yugens-Terrain-Authoring-Toolkit"
repo: "ToumaKamijou/Yugens-Terrain-Authoring-Toolkit"
license: "MIT"
stars: 674
language: "GDScript"
created: "2026-01-11"
updated: "2026-12-28"
forks: 58
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 4
size_kb: 37181
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2126571799551099313"]
fetched_at: "2027-01-02T06:39:21.303969+00:00"
---

# Yūgen's Terrain Authoring Toolkit

## 出来ること

- Godot向けの高さマップ式地形編集プラグイン。ブラシで地形セルを上げ下げし、高さを指定値に揃えたり、隣接セルの平均高さに応じて滑らかにしたりできます。2点間に直線または曲線を描いて橋を作成できます。草インスタンスの表示を決めるマスクの塗装、地形頂点への最大255種類のテクスチャ塗装、花の配置にも対応。地形のインポート・エクスポート、高さマップ抽出、チャンクやNavMeshの管理、風・ポストプロセス・テクスチャブレンド・セルシェーディング等の設定機能も記載されています。地形編集は高さマップ式のため、ブラシによる押し出し方向はY軸の正負です。

## 目的・背景

- Godot内で3Dピクセルアートゲーム向けの地形制作を簡単に行えるよう開発されたプラグイン。READMEでは、幅広いゲームや実験にも利用できると作者が説明しています。

## 依存関係

- READMEに外部依存関係の一覧はありません。

## 実行条件

- READMEによるとForward+と限定的なCompatibilityレンダリングに対応し、MobileおよびWebレンダリングは非対応です。一部デバイスではゲーム実行時にD3D12で地形マテリアルが正しく読み込まれない既知の問題が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubの最新安定版をダウンロードまたはcloneし、プロジェクトのaddonフォルダーからプラグインを自分のGodotプロジェクトへコピーします。GodotのProject SettingsでPluginsを開き、プラグイン名のチェックボックスを有効にします。

## 変更履歴

- 2027-01-02: 初回登録
