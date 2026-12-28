---
name: "Yuzu-TTS Mini"
genre: "tts-audio"
url: "https://github.com/skins-777/Yuzu-TTS-Mini"
repo: "skins-777/Yuzu-TTS-Mini"
license: "Apache-2.0"
stars: 15
language: "Python"
created: "2026-12-26"
updated: "2026-12-26"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 14042
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度・認識誤り率・UTMOS値・盲聴結果は作者による報告で、独立実測ではない。盲聴は作者1人によるもの。学習一式と元音声はこのリリースに含まれない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137162915010711664"]
fetched_at: "2026-12-28T02:42:13.165278+00:00"
---

# Yuzu-TTS Mini

## 出来ること

- 英語の単一話者音声をローカルで合成できる。READMEでは、Python 3.12環境で依存関係を導入後、テキストから24 kHzモノラルWAVを生成する手順を案内している。依存関係の導入後は合成にGPU、APIキー、ネットワーク接続を必要としないと記載。

## 目的・背景

- 作者は、自然な発話を単一CPUスレッドでオフライン合成することを目標に、RTX 2070でモデルをゼロから学習したと説明している。学習データは1人の朗読による8時間58分の音声で、TTS教師や合成音声は使っていないとのこと。

## 依存関係

- READMEの手順は新規のPython 3.12環境で`python -m pip install -r requirements.txt`を実行する。複数行を扱う例ではPyTorchと`YuzuMini`を読み込み、スレッド数を1に設定している。Python、PyTorch、NumPyなどの追加容量が必要。

## 実行条件

- ZIPを展開し、`yuzu_tts.py`のあるフォルダーで実行する。例: `python yuzu_tts.py "Could you tell me when the next train leaves?" train.wav`。出力は24 kHzモノラルWAV。READMEでは合成は単一CPUスレッドで動作し、GPU不要としている。英語の1話者のみ。数字や略語は綴りで入力するのが望ましく、複数の読み方がある名前や語は誤る場合がある。

対応言語: 音声合成の入力テキストは英語。モデルは英語の単一話者音声として説明されている。（出典: https://github.com/skins-777/Yuzu-TTS-Mini）
日本語対応: 日本語音声合成の対応はREADMEに記載なし。確認できるのは英語の単一話者音声。（出典: https://github.com/skins-777/Yuzu-TTS-Mini）

## 最短手順

- 1. GitHub ReleaseのZIPを取得して展開する。
2. 新規のPython 3.12環境で`python -m pip install -r requirements.txt`を実行する。
3. `python yuzu_tts.py "Could you tell me when the next train leaves?" train.wav`を実行し、生成されたWAVを再生する。
README記載のベンチマークではRyzen 7 5700XのCPUスレッドで中央値47.4倍リアルタイムと報告されているが、これは作者の72文テストにおける測定であり、配布先環境での性能を保証しない。

## 変更履歴

- 2026-12-28: 初回登録
