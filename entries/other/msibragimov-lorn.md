---
name: "Lorn"
genre: "other"
url: "https://github.com/Msibragimov/lorn"
flags: ["unverified"]
risk_notes: "READMEにある「友人とプレイテストした」という記述は作者の報告で、独立検証は未確認。コードはMITとREADMEに記載されているが、同梱アセットはBrackeys' Platformer Bundle（CC0）由来との記載のみで、個別の利用条件や再配布条件はこのREADMEだけでは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "Msibragimov/lorn"
stars: 1
forks: 0
open_issues: 0
size_kb: 1722
language: "GDScript"
created: "2026-12-15"
updated: "2026-12-15"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132777688771498301"]
fetched_at: "2026-12-26T09:55:49.016544+00:00"
---

# Lorn

## 出来ること

- Godot 4.6製の2D精密ピクセルプラットフォーマー。メインルートは中程度の難易度で、全11枚のコイン収集では危険な脇道、崖際の落下、狭い移動足場のタイミングが求められる。緑・赤のスライムや、地形内に配置された短い案内文がある。ブラウザーでプレイでき、プロジェクトをGodotで開いてローカル実行できる。

## 目的・背景

- 作者は、通常クリアと全コイン収集で難易度を分けたレベル設計を掲げる。READMEによると、Godotを学びながら制作し、プレイヤーとスライムの基本的な仕組みはBrackeysの初心者向けチュートリアルを基礎にした一方、レベル構成、障害物配置、コイン経路、難易度調整は独自に行った。友人が100%クリアまで繰り返し挑戦したという記述は作者の報告。

## 依存関係

- READMEはGodot 4.6以上を指定。コードとシーンにはMIT Licenseと記載がある。素材についてはBrackeys' Platformer Bundle由来でCC0との作者記載があるが、README内では素材ごとの内訳や配布条件を確認できない。

## 実行条件

- Godot 4.6以上で`project.godot`を開き、F5で`scenes/game.tscn`を実行する。操作はA/Dまたは左右矢印で移動、Space/W/上矢印でジャンプ。READMEには、`export_presets.cfg`のWebプリセットでCOOP/COEPヘッダーのない静的ホスト向けの単一スレッドWebAssembly版を出力できるとある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザー版はREADMEの「Play Lorn in your browser」リンクから開く。ローカルではリポジトリを取得し、Godot 4.6以上で`project.godot`を開いてF5を押す。

## 変更履歴

- 2026-12-26: 初回登録
