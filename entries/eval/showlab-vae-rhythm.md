---
name: "VAE Rhythm"
genre: "eval"
url: "https://github.com/showlab/vae-rhythm"
flags: ["unverified"]
risk_notes: "README記載の精度や比較結果は作者側の報告で、独立した実測としては確認していない。低モーション、フレームレート変換、アップスケーリング、強い再エンコードで信号が弱まるとREADMEに記載。"
repo: "showlab/vae-rhythm"
stars: 7
forks: 0
open_issues: 1
size_kb: 32759
language: "Python"
created: "2026-11-16"
updated: "2026-11-18"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 6
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123325404932985175"]
fetched_at: "2026-12-24T23:15:03.093914+00:00"
---

# VAE Rhythm

## 出来ること

- 動画をWan2.1のVAEで複数の開始オフセットから再構成し、再構成誤差に現れる周期性を測る。READMEでは、学習なしのスコア計算、既存検出器スコアへの追加、実動画とVAE再構成動画のペア生成、CaDetによる判定の各機能を案内している。精度や既存手法との比較はREADMEに掲載された作者側の評価結果。

## 目的・背景

- 時間方向にフレームをまとめてデコードする因果的な動画VAEでは、フレームのグループ内位置によって再構成忠実度が変わり、誤差に周期的な痕跡が生じるという考え方を利用する。READMEは、この痕跡を生成動画の手掛かりとして説明し、弱い痕跡だけでは実動画と判断できないと注意している。

## 依存関係

- README記載の導入手順はPython 3.10環境、ffmpeg、pipによる`.[cadet,dev]`のインストールを使用。初回利用時にHugging FaceからWan2.1 VAEを取得する。CaDet利用時は`timm`経由のDINOv3 ViT-L/16重みも必要で、取得できない場合はHugging Faceでのライセンス同意とログインが必要とされる。

## 実行条件

- READMEではLinuxでテスト済み、macOSはCPUテストで動作すると記載。スキャンと学習にはCUDA GPUが必要で、720pスキャンは24 GB GPUで可能、`--batch 2`では約40 GB必要との説明がある。ffmpeg 4.4以上とlibx264・libx265がPATH上に必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリをcloneし、Python 3.10のconda環境を作成、ffmpegを導入した後、`pip install -e ".[cadet,dev]"`を実行する。学習なしのスキャンは`vae-rhythm scan generated.mp4 real.mp4 --out scan_out/`。結果には周期性統計や残差曲線が出力される。弱い周期性は実動画である証拠とはならず、READMEは通常の生成解像度に近い設定でのスキャンを案内している。

## 変更履歴

- 2026-12-24: 初回登録
