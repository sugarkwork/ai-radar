---
name: "anima-cpu"
genre: "image-gen"
url: "https://github.com/sepiablue-ai/anima-cpu"
repo: "sepiablue-ai/anima-cpu"
license: "MIT"
stars: 13
language: "Shell"
created: "2026-12-13"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 2841
archived: false
flags: ["unverified"]
risk_notes: "速度・画質の数値はREADME記載の作者による測定で、独立実測ではない。Q3/Q4比較の画質・メモリ値は自作Q4での測定であり、install.shが取得する公開Q4_K_Mでは比較項目が未計測。Museは共有CPUで測定値が変動するとREADMEに記載されている。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/sep_is_heim/status/2135908077841092709"]
fetched_at: "2026-12-24T16:50:51.861002+00:00"
---

# anima-cpu

## 出来ること

- READMEによると、stable-diffusion.cpp由来のCPU向けsd-cliと最小構成モデルを使い、Animaのイラストを生成する。キャラクターLoRAの変換・適用、SnapRefによる参照画像からのキャラクター再現、二段階生成の手順も案内している。

## 目的・背景

- GPUなしのCPU環境（Muse VMなど、空きメモリ約1.1GB）でAnimaを生成するための手順とスクリプト。作者は非公式プロジェクトと説明し、Anima開発元、stable-diffusion.cpp、SnapRefとは無関係としている。

## 依存関係

- README記載のインストールにはcurl、sha256sum、unzipまたはpython3が必要。sd-cliはlibgomp.so.1を使用し、ない場合はlibgomp1等の導入が必要。モデル等はリポジトリに同梱されず、install.shが配布元から取得する。

## 実行条件

- READMEのインストール対象はLinux x86_64。モデル等を含め保存容量は合計約2GBとされる。生成は1枚ずつフォアグラウンドで行うよう案内されており、Muse VMでは共有CPUのためチャット応答が遅くなる場合があると作者が説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`git clone --depth 1 https://github.com/sepiablue-ai/anima-cpu ~/anima-cpu` の後、`bash ~/anima-cpu/install.sh` を実行する。SnapRefを使う場合は `bash ~/anima-cpu/install.sh --snapref` を実行する。生成コマンド例やLoRA変換手順はリポジトリ内の `skills/anima-cpu/SKILL.md` にある。

## 変更履歴

- 2026-12-24: 初回登録
