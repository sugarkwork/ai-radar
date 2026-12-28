---
name: "Flash"
genre: "model-serving"
url: "https://github.com/freesolo-co/flash"
repo: "freesolo-co/flash"
license: "Apache-2.0"
stars: 2
language: "Python"
created: "2026-06-19"
updated: "2026-12-26"
forks: 0
open_issues: 9
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 46243
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は自己ホストのGPU backendをModalとNebiusの2種としているが、現行SELF_HOSTING.mdの自己ホスト要件はRunPod、Lambda、Vastのいずれか1つ。READMEはCLIのPythonを3.11〜3.12に限定していない。版差の可能性は未確認。 投稿の「自托管はModalまたはNebiusのみ」という説明は現行SELF_HOSTING.mdと不一致。同書はRunPod、Lambda、Vastのいずれか1社のGPUアカウントを要件としており、Nebius Spotの説明は別項目にある。READMEはクライアントにPython 3.11〜3.12限定とは記載していない。投稿記載のv1.5.102と閲覧したmainブランチ資料の版対応は確認できていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137211953076670785"]
fetched_at: "2026-12-28T03:08:06+00:00"
---

# Flash

## 出来ること

- READMEによると、TOMLで学習runを記述し、オープンウェイトモデルのLoRA post-trainingとしてSFT、GRPO、on-policy distillationを実行する。FlashはGPUを割り当て、学習、checkpointのストリーミング、学習済みadapterのserveを行うと説明されている。READMEはクライアントとコントロールプレーンを含むプロジェクトと説明し、自己ホスト構成はSELF_HOSTING.mdに記載。

## 目的・背景

- READMEでは、Freesoloのホスト型post-trainingサービス向けのクライアントとcontrol planeとして説明されている。SELF_HOSTING.mdには、自分のGPUアカウントを使い、Freesolo backendなしでcontrol planeを運用する構成も案内されている。学習効率やコスト削減の程度は独立に確認していない。

## 依存関係

- READMEはCLIに宣言済みruntime dependencyがないと記載。自己ホストcontrol planeのQuickstartは`freesolo-flash[server]`をインストールし、GPU providerの認証情報、書き込み権限のあるHugging Face token、namespace、plane用auth keyを設定する。GPU providerはRunPod、Lambda、Vastのいずれか1つでよいとSELF_HOSTING.mdに記載。Nebius Spotを使う場合は別途Nebius CLI/profile、tenant・regionごとのproject、subnet、GPU host image等を設定する。

## 実行条件

- READMEにある基本例は`pip install freesolo-flash`、`FREESOLO_API_KEY`設定、`flash login`、`flash train run.toml`。SELF_HOSTING.mdの自己ホスト例ではserver extraを導入し、planeを起動後、クライアントから自分のplaneへloginして学習を開始する。自己ホストではプロバイダ認証とHugging Face書き込みtoken等が必要。Nebius Spotは`[gpu] spot = true`で選択し、資料はSpotがModalやon-demandへfallbackしないと説明。投稿のPython 3.11〜3.12限定という主張はREADMEで確認できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順：`pip install freesolo-flash`、`FREESOLO_API_KEY`を設定、`flash login`、TOML設定ファイルを用意して`flash train run.toml`。自己ホストの場合は公式SELF_HOSTING.mdのQuickstartに従ってserver extra、認証情報、`flash-server`を設定し、クライアントの`--api-url`を自分のplaneに向ける。

## 変更履歴

- 2026-12-28: 初回登録
