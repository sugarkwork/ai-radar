---
name: "Bloodlathe"
genre: "3d-motion"
url: "https://github.com/Sstobo/bloodlathe"
repo: "Sstobo/bloodlathe"
license: "MIT"
stars: 331
language: "JavaScript"
created: "2026-12-30"
updated: "2027-01-01"
forks: 44
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 35094
archived: false
flags: ["unverified"]
risk_notes: "READMEは初期試行段階で変更が速く、破損する可能性があると明記。Linux/WSLで画像生成を自動発注する機能は未試行。READMEの実装言語はBloodと説明されている一方、GitHubの言語欄はJavaScript。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/694rux/status/2138915987386962183"]
fetched_at: "2027-01-01T10:46:53.621881+00:00"
---

# Bloodlathe

## 出来ること

- 入力画像をエージェントが説明し、画像生成器が8方向の絵を作成。その絵をもとに通常のコードで形状を削り出し、色と骨を加え、動きの記録を含む.glbを生成する。歩行はキャラクター自身の重さから計算するとREADMEは説明している。人、怪物、動物、恐竜、ヘビ、ムカデ、車、船、建物などを挙げている。READMEは同じ絵から同じモデルが得られること、GPUが不要であることも説明している。

## 目的・背景

- ゲーム向けのキャラクター、クリーチャー、プロップを、コーディングエージェントが作成・変更できるツールとして提供する。READMEでは、画像生成は複数方向の絵を描く用途に限り、3D化は通常のコードで行う設計としている。

## 依存関係

- Node.js 22以降、Clang 16以降、画像を参照画像として扱い長い指示に従える画像生成器、画像を確認してコマンド実行できるコーディングエージェントが必要とREADMEにある。

## 実行条件

- MacはApple silicon M1以降・macOS 15以降。LinuxはUbuntu 24.04以降またはDebian 13で、ARMまたはIntel/AMDの指定CPU。Windowsは実験扱いで、Windows 10 2004以降またはWindows 11上のWSL 2内で動作する。メモリは簡易生成8GB、仕上げ工程16GB、空き容量約5GB。生成にGPUは不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MacではNodeとAppleのコンパイラを用意し、`git clone https://github.com/Sstobo/bloodlathe && cd bloodlathe`、`./bloodlathe setup`を実行する。LinuxはREADME記載のパッケージ導入後に同じcloneとsetupを実行。WindowsはWSL 2のUbuntu内でLinux手順を行う。セットアップ後、画像を用意してエージェントにREADMEの例に従って依頼する。

## 変更履歴

- 2027-01-01: 初回登録
