---
name: "kome-tts"
genre: "tts-audio"
url: "https://github.com/satoru-net/kome-tts"
repo: "satoru-net/kome-tts"
license: "Apache-2.0"
stars: 6
language: "Python"
created: "2026-12-27"
updated: "2026-12-27"
forks: 0
open_issues: 0
commits_30d: 32
commit_cadence: "daily"
commits_90d: 32
size_kb: 2624
archived: false
flags: ["unverified"]
risk_notes: "作者のREADMEには商用利用時に学習音声の由来を考慮するよう記載があるが、学習元音声データの内訳は公開されていない。README記載の速度・精度・サイズ比較は作者による測定であり、独立検証ではない。README抜粋末尾が途中で切れているため、記載範囲外の追加条件は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/satorunet/status/2137059226774389001"]
fetched_at: "2026-12-27T08:57:38.288119+00:00"
---

# kome-tts

## 出来ること

- 日本語テキストを音声合成する試作版TTSエンジン。音響モデルは15.8KB、30.4KB、58.9KBの3サイズで、OSの辞書機能から読みを取得し、軽量モデルでアクセントを推定する。サンプリング周波数は24kHz、音声は女性音声1種（mio）。作者の測定では、Mac（M3 Max、CPUのみ）で短い文を16〜19msで合成。音声の自然性は未評価で、人名・地名・専門用語や文脈依存の漢字を誤読することがある。

## 目的・背景

- OS標準の読み取得機能を使って読み推定モデルを省き、モデルの役割をアクセント推定に限定することで小型化したとREADMEに説明されている。音響モデルはchibi-ttsを教師とする知識蒸留、アクセントモデルはchibi-yomiを教師とする学習。

## 依存関係

- ビルドにはRust（READMEでは1.95で確認）が必要。macOSの手順ではXcodeも必要。iOS手順ではRustのaarch64-apple-iosターゲット、Windowsクロスビルド手順ではmacOS上のllvm-mingwを使用する。ブラウザ版はchibi-yomiを読み・アクセント推定に使い、初回に約6.8MBとREADMEに記載。

## 実行条件

- 日本語専用。macOS・iOSはCFStringTokenizer、WindowsはJapanesePhoneticAnalyzerで読みを取得する構成で、対応するOSの読み取得機能が必要。READMEではmacOSとiOS、Windows 11 ARM64の動作確認を記載し、Windows x64は未確認。辞書内蔵版はJavaScriptとWebAssemblyで動作し、macOSのNode.jsとChromeで確認、その他環境は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソース取得後、`cd ~/kome-tts/ios/engine`でエンジンのディレクトリへ移動する。macOSでは`cargo build --release --target aarch64-apple-darwin`でビルドし、README記載の`swiftc`コマンドで`say`を作成する。`echo '橋の端で、箸を拾った。' | ./say App/Data out`のように1行1文を入力し、出力されたWAVを再生する。READMEではビルド済みバイナリは配布していないとしている。

## 変更履歴

- 2026-12-27: 初回登録
