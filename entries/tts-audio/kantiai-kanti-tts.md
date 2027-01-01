---
name: "Kanti Tiny"
genre: "tts-audio"
url: "https://github.com/kantiai/kanti-tts"
repo: "kantiai/kanti-tts"
license: "Apache-2.0"
stars: 438
language: "C"
created: "2026-12-27"
updated: "2027-01-01"
forks: 51
open_issues: 5
commits_30d: 58
commit_cadence: "daily"
commits_90d: 58
size_kb: 4240
archived: false
flags: ["unverified"]
risk_notes: "READMEでは入力音声言語を英語と説明している。ESP32各機種の実測値は版ごとに異なり、1.0.2や一部ボードの速度は計算値と明記されている。READMEの提示内容が途中で終わっており、全対応ボードや実行条件は確認できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Ryrenz/status/2138909595607130184"]
fetched_at: "2027-01-01T16:54:20.210536+00:00"
---

# Kanti Tiny

## 出来ること

- READMEは、英語テキストから24 kHz音声を生成する小型TTSとして説明している。C APIの`kt_init()`、`kt_say()`で音声サンプルをコールバックへ渡し、例では24 kHzモノラルWAVを書き出す。`kt_speed()`で速度を0.5〜2倍に変更でき、ピッチは維持されるとの記載がある。READMEは数値・日付・単位などを読み上げる規則も説明している。

## 目的・背景

- READMEは、辞書と読み上げ規則を含む小型の音声合成エンジンとして紹介し、ESP32-S3向けのサイズや組み込み利用例を示している。エンジンにPython、外部モデルファイル、OS呼び出しが不要との説明もREADMEにある。

## 依存関係

- README記載のmacOS/Linuxでのビルドにはgit、C99コンパイラ（ClangまたはGCC）、GNU Makeが必要。自動再生の`make say`はmacOSの`afplay`またはLinuxの`aplay`が利用可能な場合に使用する。Python利用では`pip install kanti-tts`、WebまたはNodeでは`npm install kanti-tts`の案内がある。

## 実行条件

- READMEの基本手順はmacOSまたはLinuxを対象とし、オフラインになる前に必要なビルドツールを用意する。組み込み向けにはESP32-S3で約0.5 MBの作業メモリが必要との記載がある。READMEは複数のESP32実機での過去の実行と、版や機種によって計算値である速度を区別している。

対応言語: 音声合成の入力テキストは英語。READMEでは他の自然言語の対応は確認できない。（出典: https://github.com/kantiai/kanti-tts）
日本語対応: 日本語入力への対応はREADMEに明記されていない。（出典: https://github.com/kantiai/kanti-tts）

## 最短手順

- READMEにあるmacOS/Linuxの手順：`git clone https://github.com/kantiai/kanti-tts`、`cd kanti-tts`、`make kanti`、`./kanti "Your coffee is ready." kanti.wav`。生成されたWAVを音声プレーヤーで開く。`make test`は50文についてサンプル数とチェックサムを参照結果と比較する手順として記載されている。

## 変更履歴

- 2027-01-01: 初回登録
