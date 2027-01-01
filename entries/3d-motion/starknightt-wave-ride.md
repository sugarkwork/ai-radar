---
name: "Wave Ride"
genre: "3d-motion"
url: "https://github.com/StarKnightt/wave-ride"
repo: "StarKnightt/wave-ride"
license: "MIT"
stars: 23
language: "HTML"
created: "2026-12-22"
updated: "2026-12-31"
forks: 5
open_issues: 1
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 19
size_kb: 15814
archived: false
flags: ["unverified"]
risk_notes: "性能値はREADME記載の作者測定で、RTX 4060とRyzen 5 7600Xなど記載条件に基づく。READMEでは実行したGPUは1台のみとされ、他のGPUでの動作・性能は不明。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138241439125717086"]
fetched_at: "2027-01-01T03:01:17.411275+00:00"
---

# Wave Ride

## 出来ること

- READMEによると、ブラウザーで波のチューブ内を進む映像を見たり、キーボードとマウスで波に乗ったりできる。波、水中の光、水しぶき、イルカ、音をコードで生成する構成と、波の形状・光の表現などの説明がある。

## 目的・背景

- 大きな波のチューブ内を進む体験をブラウザーで表現するプロジェクト。READMEには、静止画・モデル・音声素材をダウンロードせず、three.jsとWebGPUで制作したと記載されている。

## 依存関係

- README記載の変更・ビルド手順ではpnpmを使用する。映像記録にはffmpegとNVENCが必要。テスト用ツールはPlaywrightのChromiumを使い、READMEではWindowsとNVIDIA GPU向けとしている。

## 実行条件

- READMEではWebGPU対応の現行ChromeまたはEdgeを使うよう案内している。操作にはキーボードが必要で、スマートフォン向け操作はない。ローカルではindex.htmlをChromeまたはEdgeで開く方法と、pnpm install後にpnpm devを実行する方法が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルで変更する場合は、リポジトリをcloneし、プロジェクトディレクトリでpnpm install、続けてpnpm devを実行する。再ビルドにはpnpm buildを使う。READMEには操作キーとしてA/Dまたは左右矢印、W、Space、C、R、Esc、Mとマウス操作が説明されている。

## 変更履歴

- 2027-01-01: 初回登録
