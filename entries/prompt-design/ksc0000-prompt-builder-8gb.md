---
name: "prompt-builder-8gb"
genre: "prompt-design"
url: "https://github.com/ksc0000/prompt-builder-8gb"
repo: "ksc0000/prompt-builder-8gb"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-28"
updated: "2026-12-28"
forks: 0
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 3947
archived: false
flags: ["unverified"]
risk_notes: "READMEの実行確認環境はWindows 11で、Linuxは未確認。VRAM 8 GBでの動作や生成結果の記述はREADME上の説明であり、独立した実測としては確認していない。README記載の依存モデル・カスタムノードは別途入手が必要で、それぞれの利用条件を確認する必要がある。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/chrysant_assets/status/2137436785538126150"]
fetched_at: "2026-12-28T07:19:36.975931+00:00"
---

# prompt-builder-8gb

## 出来ること

- ローカルのWeb画面で、ボタンや自由入力からComfyUI用プロンプトを組み立てて生成できます。READMEにはAnimagine XL 4.0、FLUX.2 klein 4B、Wan2.2 TI2V-5B GGUF Q5_K_Mの各モード、組み込みテンプレート166種、生成プロンプトのコピー、履歴・プリセット、画像や動画のギャラリーが記載されています。

## 目的・背景

- READMEでは、VRAM 8 GBのGPUで使えるようモデル・解像度・手順を絞ったローカル画面として説明されています。VRAM 8 GBでの動作はREADMEの説明として記載されており、独立した実測結果ではありません。

## 依存関係

- README記載の依存先はComfyUI、各モードで使うモデル重み、Wan用のComfyUI-GGUFカスタムノードとその`gguf`パッケージです。往復（ピンポン）動画の作成時はffmpegが必要です。Node.jsは不要と記載されています。

## 実行条件

- README記載の条件はNVIDIA GPUとVRAM 8 GB以上、Animagineで空きコミット14 GiB以上、klein・Wanで20 GiB以上、Python 3.10以上です。FLUX.2とWan2.2に対応するComfyUIが必要です。確認環境はWindows 11で、Linuxは未確認とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリのフォルダを配置し、`config.example.json`を`config.json`にコピーしてComfyUIの実行パスなどを設定する。
2. READMEのモデル表を参照し、各モデルを指定されたComfyUIの`models`配下に配置する。Wanを使う場合はComfyUI-GGUFを`custom_nodes`に入れ、ComfyUIのPython環境へ`requirements.txt`の依存を入れる。
3. `python -I runner.py --check`でノード名・入力名・モデル名を確認する。
4. `start.bat`を起動し、モードを選んでテンプレートやボタンからプロンプトを組み立て、「生成する」を実行する。

## 変更履歴

- 2026-12-28: 初回登録
