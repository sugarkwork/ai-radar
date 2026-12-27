---
name: "ComfyUI Waxa Tools"
genre: "other"
url: "https://github.com/kaerozhi/comfyui-waxa-tools"
repo: "kaerozhi/comfyui-waxa-tools"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-16"
updated: "2026-12-16"
forks: 1
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 356
archived: false
flags: ["unverified"]
risk_notes: "添付READMEは「Any client that can re」で途切れているため、その後の記載は確認できていない。READMEに記載された機能・要件は作者による説明で、独立した実機検証は行っていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/kaero/status/2131296500546445395"]
fetched_at: "2026-12-27T19:41:17.057100+00:00"
---

# ComfyUI Waxa Tools

## 出来ること

- READMEの説明では、ComfyUIアクションバーにCPU・RAM・NVIDIA GPU利用率・VRAM・温度・消費電力を表示する。各指標の60サンプル履歴を表示し、2秒間隔で更新する。キャッシュ消去ボタンはキャッシュ済みモデル、実行キャッシュ、CUDA allocatorのメモリを解放する。モニター表示の切り替え、キャンバスのコンテキストメニューからのキャッシュ消去にも対応すると説明されている。

## 目的・背景

- READMEによると、ComfyUI_Vitalsを大幅に簡略化したforkで、アクションバーのモニター機能だけを残し、サイドバーや独立表示などを取り除いたもの。ワークフローにノードや接続を追加せず、資源状況を確認する用途として説明されている。

## 依存関係

- README記載の要件はPython 3.10以上、CPU/RAM表示用のpsutil>=5.9.8、GPU表示用のnvidia-ml-py>=12.560.30と動作するNVIDIAドライバー、ComfyUIが提供するaiohttp。CPU/RAM表示はNVIDIA GPUなしでも利用できるとされる。

## 実行条件

- READMEでは、デスクトップ版ComfyUIと現行フロントエンドを要件とし、ComfyUI 0.45.0 / frontend 1.59.1でテストしたと記載している。AMD、Intel、Apple GPUおよびMIG固有の監視は未実装とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをComfyUI/custom_nodes/comfyui-waxa-toolsに配置し、ComfyUIを実行するPython環境で `python -m pip install -r custom_nodes/comfyui-waxa-tools/requirements.txt` を実行する。Windows portableではREADME記載の `python_embeded\python.exe` コマンドを使い、ComfyUIを再起動してブラウザーをハードリフレッシュする。グラフにノードを追加する手順はない。

## 変更履歴

- 2026-12-27: 初回登録
