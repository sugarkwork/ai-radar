---
name: "Silvex"
genre: "other"
url: "https://github.com/zidhuship/silvex"
repo: "zidhuship/silvex"
license: "GPL-3.0"
stars: 673
language: "Swift"
created: "2026-12-23"
updated: "2026-12-28"
forks: 52
open_issues: 2
commits_30d: 50
commit_cadence: "daily"
commits_90d: 50
size_kb: 8772
archived: false
flags: ["unverified"]
risk_notes: "READMEの動作確認はMacBook Air M5・メモリ16 GBの1台のみ。ゲームの実フレームレートを向上させるものではなく、生成フレームで見た目の動きを滑らかにすると説明されている。READMEの要件は対応するXbox Series版のゲームを利用する権利があること。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/RoundtableSpace/status/2137447205791203433"]
fetched_at: "2026-12-28T09:25:54.685510+00:00"
---

# Silvex

## 出来ること

- READMEによると、SilvexはApple Silicon Mac向けのネイティブゲームランチャーで、エンジンのセットアップ、Mac向けの画質調整、ゲーム起動を行う。2倍・3倍・4倍のフレーム生成、MetalFXまたはFSR、Macの発熱による性能低下を抑える負荷調整、コントローラー・キーボード・マウス、MOD、セーブ共有に対応すると記載されている。ゲーム本体やダウンロードリンクは含まれず、利用者が所有するゲームを用意する。

## 目的・背景

- READMEは、Apple Silicon Macで対応ゲームをセットアップして起動し、画質や表示の滑らかさを調整するためのランチャーとして説明している。READMEの測定説明では、生成フレームは表示を滑らかに見せるが、ゲーム自体を速くするものではない。

## 依存関係

- セットアップにはRosettaとAppleの無料Game Porting Toolkitが必要。ソースからビルドする場合はApple Command Line Toolsが必要。

## 実行条件

- Apple Silicon Mac、メモリ16 GB、macOS 26.4以降を推奨要件として記載。M3以降がより適するとされる。macOS 15〜26.3では旧エンジンをMac上でビルドし、約1時間かかるとREADMEにある。エンジン用2 GB、シェーダー用4 GBに加えてゲーム本体の空き容量が必要。利用権のある互換Xbox Series版ゲームが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ReleasesからSilvex.dmgを取得し、SilvexをApplicationsへドラッグする。2. macOSの「システム設定 → プライバシーとセキュリティ → このまま開く」で一度許可する。3. SilvexのSetupを開き、エンジンをセットアップする。4. ゲームを追加してPlayを押す。シェーダーのコンパイル中は最初の数分が遅いとREADMEに記載。

## 変更履歴

- 2026-12-28: 初回登録
