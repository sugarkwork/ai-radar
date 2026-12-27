---
name: "FlashCUA"
genre: "agent-framework"
url: "https://github.com/Pranjal2041/FlashCUA"
repo: "Pranjal2041/FlashCUA"
license: "Apache-2.0"
stars: 447
language: "Python"
created: "2026-12-18"
updated: "2026-12-26"
forks: 36
open_issues: 6
commits_30d: 40
commit_cadence: "daily"
commits_90d: 40
size_kb: 55464
archived: false
flags: ["unverified"]
risk_notes: "性能値と精度に関する記述はREADMEおよび作者側の報告に基づき、独立検証は未実施。ライブ実行には有料GPU環境が必要で、READMEは分離したデスクトップの使用とプライバシー・デプロイ資料の確認を案内している。モデル重みは別配布で各自用意する。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TiagerBao/status/2136824607286161509"]
fetched_at: "2026-12-27T01:03:18.453525+00:00"
---

# FlashCUA

## 出来ること

- 画面をVLMで読み取り、クリックやキー入力をストリームでデスクトップへ送るGUI操作システム。READMEはLinuxクライアントで画面の変更タイルを送り、macOSではHEVC動画を送れると説明している。操作命令は独自のRIL形式で、モデルが命令を生成中に文字入力を開始できる。作者側の測定として、Qwen4-35B-A3Bと単一B300を使い追加学習なしの短いターンで画面取得から操作まで約100 ms、Aim Trainerの30ターゲット平均で219 ms/ターゲットと記載。Aim Trainerではブラウザー描画とクライアントの画面取得待ちも時間に含む。

## 目的・背景

- モデル推論だけでなく、画面転送、前処理、操作命令のプロトコルと実行を含むGUIエージェントの遅延を抑えることを目的とする。READMEは、モデルが次のターンを待つ間のスクリーンショット圧縮、QUIC接続の維持、投機的デコード用カスタムCUDAカーネルなどを構成要素として挙げる。README記載の限界として、一部モデルはクリック位置が目標から約40ピクセルずれることがあり、固定応答のクイックスタートではモデルのターゲット選択精度を測れない。これらの性能・限界は作者側の記述で、独立実測ではない。

## 依存関係

- CPUのみのクイックスタート検査はLinux x86-64、Python 3.12、Git、Bash、Cコンパイラ、安定版Rust/Cargo、Xvfb、xvfb-run、xauthを要求する。ライブ実行には別途モデル環境が必要。READMEではModal上のQwen4実行にB300アクセスと、`rt-vllm-models`ボリューム内のQwen4 NVFP4重み、tokenizer、互換processorを用意するとしている。ローカルGPU実行はLinux上でninferサーバーを使い、現状forkからのビルドが必要と記載。

## 実行条件

- READMEのCPUクイックスタートはLinux x86-64でPython 3.12を使い、CPU版PyTorch 2.14.0と`tools/requirements-test.txt`を導入してネットワークをビルド後、`python tools/check_desktop.py --out .build/demo`を実行する。これはスクリプト応答で仮想デスクトップ上のクリックを確認するもので、GPU・モデル重み・クラウド認証情報は不要。ライブQwen4はModalとモデルボリュームを設定し、README例ではB300を起動する有料GPU利用。macOSにはLiveパネルのビルド・接続手順が別途ある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux x86-64でREADME記載のPython 3.12等の前提を用意し、リポジトリをcloneして仮想環境を作成。READMEのコマンドに従いCPU版`torch==2.14.0`と`tools/requirements-test.txt`を入れ、`live/net/build.sh`、続けて`python tools/check_desktop.py --out .build/demo`を実行する。各プロファイルが緑色の帯の座標`(511, 413)`をクリックする想定で、`.build/demo/qwen4/index.html`からフレームと操作を確認できる。ライブ実行を行う場合はREADMEが指定するModal・モデル準備を先に行う。

## 変更履歴

- 2026-12-27: 初回登録
