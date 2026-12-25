---
name: "LightHarness"
genre: "3d-motion"
url: "https://github.com/lyf1212/LightHarness_Code"
repo: "lyf1212/LightHarness_Code"
license: "unknown"
stars: 7
language: "Python"
created: "2026-11-18"
updated: "2026-11-18"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 21805
archived: false
flags: ["unverified"]
risk_notes: "README記載の定量比較はリポジトリ作者による報告で、独立検証ではありません。実際の再構成には4つのモデル環境と重み、設定したAPIエンドポイントへのアクセスが必要です。ライセンスはGitHub API上で不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123657601762111558"]
fetched_at: "2026-12-25T13:49:22.716894+00:00"
---

# LightHarness

## 出来ること

- 単一画像から、オブジェクト・マテリアル・照明を持つ編集可能なBlenderシーンを生成する研究用システム。READMEは、生成器と検証器を反復する構成、明示的な光源配置のための照明推論メモリ、形状・マテリアル・照明の証拠を挙げています。作者報告の比較表ではLightHarnessのPSNR 15.03、SSIM 0.486、LPIPS 0.437、DreamSim 0.216です。

## 目的・背景

- 静止画像に見える照明や影を、シーン内の光源・形状・マテリアルとして扱い、照明を変更しても編集可能な3Dシーンを作ることを目指す研究プロジェクトです。READMEの定量結果は作者による報告です。

## 依存関係

- READMEのデモ実行にはPython 3.11、Blender 4.5.14、`requirements/dev.txt`の依存パッケージが必要です。実画像の再構成には、`docs/models.md`に記載された4つのモデル環境と重み、および設定したResponses API対応エンドポイントが必要です。プロジェクト自体はAPIアクセスを提供しません。

## 実行条件

- READMEが示す実行環境はLinux、Python 3.11、Blender 4.5.14です。Blender実行ファイルをPATHに置くか、ローカル設定ファイルで絶対パスを指定します。実再構成では画像とレンダリングが設定したAPIエンドポイントへ送信されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで仮想環境を作成し、`requirements/dev.txt`をインストールして`configs/default.json`を`config.local.json`へコピー、Blenderのパスを設定します。デモは`python -m lightagent demo --run runs/demo`で実行できます。実画像の再構成は、モデル環境と重みを準備して設定を行い、`.env`に`OPENAI_API_KEY`と`OPENAI_BASE_URL`を設定したうえで`python -m lightagent reconstruct --image /path/to/input.jpg --run runs/scene_001 --rounds 10`を実行します。

## 変更履歴

- 2026-12-25: 初回登録
