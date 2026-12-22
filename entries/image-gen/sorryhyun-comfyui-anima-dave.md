---
name: "ComfyUI-Anima-DAVE"
genre: "image-gen"
url: "https://github.com/sorryhyun/ComfyUI-Anima-DAVE"
repo: "sorryhyun/ComfyUI-Anima-DAVE"
license: "MIT"
flags: ["unverified"]
risk_notes: "READMEに記載された多様性・可読性などの効果や推奨設定の実用性は独立検証していません。"
stars: 24
forks: 6
open_issues: 0
size_kb: 32
language: "Python"
created: "2026-06-11"
updated: "2026-10-31"
archived: false
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2134198991541981329"]
fetched_at: "2026-12-22T10:16:30.445643+00:00"
---

# ComfyUI-Anima-DAVE

## 出来ること

- ComfyUIでAnima／Cosmos-`predict2` DiTおよびMOSS-Image向けに、中間特徴量の空間平均（DC成分）を初期のdenoising stepで減衰させるMODEL patchです。READMEは、同一promptでseed間の構図が似る問題に対して多様性を高める仕組みと説明しています。効果の説明はREADMEの記載で、独立実測ではありません。

## 目的・背景

- READMEによると、拡散モデルでは同じpromptのseed間で似たレイアウトに収束することがあります。DAVEは各対象blockの特徴量を空間平均μと残差h−μに分け、初期ステップのμを減衰させます。READMEは、DC成分がseed間で共有される大域的なlayout／conditioningを担い、残差がseed固有の構造を担うと説明しています。

## 依存関係

- READMEには追加依存関係はなく、ComfyUIに同梱されるtorchとnumpyを使うと記載されています。Anima用とMOSS-Image用のblock maskファイルはリポジトリに同梱されています。

## 実行条件

- ComfyUIの`custom_nodes`に導入するMODEL patchです。READMEの対象はAnima／Cosmos-`predict2` DiTとMOSS-Imageです。Anima Block Compileを併用する場合はDAVEをBlock Compileの後、KSamplerの前に接続します。カスタムsamplerがstep scheduleを公開しない場合、READMEによると`tau` gateは全stepで動作します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `ComfyUI/custom_nodes`で `git clone https://github.com/sorryhyun/ComfyUI-Anima-DAVE comfyui-anima-dave` を実行するか、ComfyUI-Managerから導入します。
2. model loaderとKSamplerの間に「Anima / MOSS DAVE (after compile)」を挿入します。Anima Block Compileを使う場合は `UNETLoader → Anima Block Compile → Anima DAVE → KSampler` の順にします。
3. 初期値は`strength=0.30`、`tau=0.06`、maskは`auto`です。READMEは`tau`を0.10以下に保つよう推奨し、広げすぎると文字や手の描写が崩れると説明しています。この設定・効果は独立検証していません。

## 変更履歴

- 2026-12-22: 初回登録
