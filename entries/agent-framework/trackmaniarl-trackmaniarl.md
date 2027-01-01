---
name: "TrackmaniaRL"
genre: "agent-framework"
url: "https://github.com/TrackmaniaRL/TrackmaniaRL"
repo: "TrackmaniaRL/TrackmaniaRL"
license: "MIT"
stars: 32
language: "Python"
created: "2024-02-29"
updated: "2026-12-28"
forks: 4
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 30
size_kb: 463120
archived: false
flags: ["unverified"]
risk_notes: "9エージェントの比較は各1シード・1マップで、ライブラリの以前のバージョンを使った結果とREADMEに記載されている。結果は保存済みドライバーについての報告であり、他のマップや環境での性能は確認できない。Windowsのゲーム操作はViGEmBusドライバーをインストールまたは修復する場合があり、Linuxゲーム対応は実験的。Linux headless backendには別途ネイティブアセットが必要とされるが、詳細な条件は添付READMEに含まれていない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2137707673688866931"]
fetched_at: "2027-01-01T06:43:28.925730+00:00"
---

# TrackmaniaRL

## 出来ること

- Trackmania 2020向けに強化学習エージェントを学習・評価するPythonライブラリ。記録したラップからの学習、ゲームを操作しながらの学習、別のネイティブ実行環境を使うheadless simulationに対応するとREADMEは説明している。CPUのみで、ゲーム・マップファイル・GPUを使わずに実行できる学習例もある。

## 目的・背景

- READMEによると、作者はTMRL-TESTで9エージェントを学習させ、シミュレーションで合計6,450万遷移を収集し、各エージェントをTrackmania 2020上で30回評価した。IQNの最速ラップは33.87秒で、作者の自己ベスト35.20秒を上回った。IQN、QR-DQN、FQF*、Qは30回すべてで作者の記録を上回ったと報告されている。各エージェントは1シード・1マップで、以前のライブラリ版を使って学習した結果である。

## 依存関係

- ゲームなしのCPU学習例では、Python 3.12の新しい環境とCPU版PyTorchを用意し、`python -m pip install trackmaniarl==1.5.2`を実行する。ゲーム上で動かす手順ではuvを使う。Windowsでは`uv sync`がシステム全体のViGEmBusドライバーをインストールまたは修復する場合があり、`--control keyboard`でその依存を避けられるとREADMEに記載されている。

## 実行条件

- CPU学習例はゲーム、マップファイル、GPUなしで実行可能とREADMEに記載されている。ゲーム連携にはTrackmania 2020とゲームセットアップ手順が必要。LinuxデスクトップでのProton経由のゲーム対応は実験的で、WSLではゲームを実行できない。Linux headless backendには別途ネイティブアセットが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ゲーム不要のCPU例は、Python 3.12の新しい環境にCPU版PyTorchを用意し、`python -m pip install trackmaniarl==1.5.2`を実行する。次にREADMEのPython例にある`cpu_dqn()`、`CueEnvironment()`、`fit()`、`load_policy()`、`evaluate()`を使って初期ポリシーと学習後ポリシーを評価する。ゲーム連携を行う場合はuvをインストールし、READMEが案内するゲームセットアップ手順に従ってから`trackmaniarl init my-agent --template trackmania`、`cd my-agent`、`uv sync`を実行する。

## 変更履歴

- 2027-01-01: 初回登録
