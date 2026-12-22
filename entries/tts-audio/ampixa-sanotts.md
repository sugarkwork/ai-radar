---
name: "sanoTTS"
genre: "tts-audio"
url: "https://github.com/Ampixa/sanoTTS"
flags: ["unverified"]
risk_notes: "WER・UTMOSは作者報告で独立検証未実施。26k版は対応ボードでの実行速度が未測定。商用利用・ライセンス条件はAmpixa Labsへの問い合わせを案内。QR版は音素変換とDSP実装が別途必要。"
repo: "Ampixa/sanoTTS"
stars: 1007
forks: 102
open_issues: 18
size_kb: 169659
language: "C"
created: "2026-07-11"
updated: "2026-12-20"
archived: false
license: "GPL-3.0"
commits_30d: 28
commits_90d: 56
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2134773548212510763"]
fetched_at: "2026-12-21T12:00:43.735758+00:00"
---

# sanoTTS

## 出来ること

- テキストから音声を合成する。作者による英語200文の評価では、26k版（53.3 KB）のWERは4.23%、UTMOSは3.69。110k版は203 KB、WER 3.89%、UTMOS 4.19。QR版は2,795 B、WER 11.04%、UTMOS 2.46。容量は声の保存データを指し、実行環境全体のサイズは含まない。

## 目的・背景

- ニューラルネットで音素、継続時間、ピッチ・有声性・スペクトル包絡を予測し、従来のDSPで波形を生成する。ブラウザや小型機器での音声合成を目的としている。

## 依存関係

- Python版の基本推論はNumPyを使用。26k版には sanotts[piper]、クラシックの欧州・アラビア語音声には sanotts[espeak] を案内。ブラウザではespeak-ngのWASM版で音素変換する。マイコンでは音素IDをホストから渡すかビルド時に生成する。

## 実行条件

- Python、Web（WASM/JavaScript）、C99、Arduino/PlatformIO向けの実装がある。作者によれば26k版は約25–40 KBの作業RAMと80–122 KBのフラッシュを使用し、対応ボードへのコンパイルは確認済み。ESP32-S3のリアルタイム速度の記載は別実装の測定で、26k版には適用できない。音声データは初回使用時に取得される。READMEはGPL-3.0、コアPythonランタイムはMITと記載し、商用利用について問い合わせを案内している。

対応言語: nano音声について英語、ドイツ語、フランス語、スペイン語、イタリア語、ベトナム語、ロシア語、ヒンディー語、インドネシア語、ネパール語を列挙。（出典: https://github.com/Ampixa/sanoTTS）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの26k版手順に従い、`pip install "sanotts[piper]"` を実行し、`sanotts say "The front door is unlocked." --voice en-hfc-26k -o out.wav` で音声を書き出す。QR版のオフライン手順は `python3 qr/qr_to_tts.py --inspect qr/sanotts_9k_qr.png` と `python3 qr/qr_to_tts.py qr/sanotts_9k_qr.png "Every weight of this voice fits inside a single QR code." -o out.wav`。任意の英語テキストには別途espeak-ngによる音素変換が必要。

## 変更履歴

- 2026-12-22: 初回登録
