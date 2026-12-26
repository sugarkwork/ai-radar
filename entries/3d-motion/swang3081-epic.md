---
name: "EPIC: Robust Self-Intersection Handling via Early Prevention in Neural Cloth Simulation"
genre: "3d-motion"
url: "https://github.com/swang3081/EPIC"
repo: "swang3081/EPIC"
license: "MIT"
stars: 16
language: "Python"
created: "2026-12-08"
updated: "2026-12-15"
forks: 2
open_issues: 0
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 18
size_kb: 24088
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132687090047386053"]
fetched_at: "2026-12-26T11:31:36.529099+00:00"
---

# EPIC: Robust Self-Intersection Handling via Early Prevention in Neural Cloth Simulation

## 出来ること

- ニューラル布シミュレーションの学習に、交差した三角形ペアの侵入深さを罰するMinkowski separation penalty（E_M）と、交差発生直前からロールアウトして損失を逆伝播するiBPTTを加える実装です。推論では1フレームにつきネットワーク予測1回で布をシミュレーションします。推論結果はOBJおよびPC2として出力でき、Blenderで再生できます。

## 目的・背景

- 布の層が浅く交差した直後は、元の側へ戻す局所補正の方向を学習しやすいという考えに基づき、交差が深くなってから修復する代わりに発生初期の予防を学習します。READMEはSENCのベンチマークで交差ペア数や絡まりフレーム数が減ったと報告しています。これらはリポジトリ作者によるベンチマーク記載です。

## 依存関係

- README記載の環境はPython 3.10、CUDA対応PyTorch 2.x、PyTorch Geometric 2.4.0です。torch_scatter、torch_sparse、numpy 1.26.4、smplx、pandas、scipy、scikit-learn、networkx、einops、omegaconf、munch、tqdm、matplotlib、tensorboardX、wandb、huepy、PyTorch3Dもインストール手順に記載されています。学習・推論にはSENCのコンパイル済み自己交差モジュールは不要とREADMEにあります。

## 実行条件

- READMEでは単一GPU環境でテストし、コードがcuda:0を使うと説明しています。学習・評価にはSENC形式のデータ、HOOD形式のディレクトリ構成、およびSMPLモデルファイルが必要です。推論例ではチェックポイント、衣服名、モーション系列を指定します。学習・推論コマンドとデータ準備の詳細は公式READMEを参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstallationに沿ってPython 3.10のconda環境と依存パッケージを準備し、SENCデータ、SMPLファイル、HOOD_DATAを設定します。推論例は `python tools/run_inference.py --checkpoint trained_models/epic.pth --garment longskirt --sequence $HOOD_DATA/validation_sequences/pose_sequences/01_01.pkl --n-steps 718 --wind 0 0 0` です。出力されたOBJまたはPC2をBlenderで再生できます。学習する場合はREADME記載のstage 1を実行し、stage 2用設定ファイルのcheckpoint_pathを設定してからstage 2コマンドを実行します。

## 変更履歴

- 2026-12-26: 初回登録
