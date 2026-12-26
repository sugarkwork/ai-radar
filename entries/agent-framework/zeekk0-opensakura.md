---
name: "OpenSakura"
genre: "agent-framework"
url: "https://github.com/zeekk0/OpenSakura"
repo: "zeekk0/OpenSakura"
license: "unknown"
stars: 109
language: "Python"
created: "2026-10-25"
updated: "2026-11-21"
forks: 23
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 10452
archived: false
flags: ["unverified"]
risk_notes: "READMEは本プロジェクトをlegacy prototypeと説明している。応答速度・VRAM使用量・料金は作者の報告値で、独立実測ではない。プロジェクト自体のライセンスはREADMEで確認できない。音声モデルには別途personal-use licenseがあり、個人・趣味利用、18歳以上、再配布禁止、動画・配信でのクレジット等の条件が記載されている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132483246718132469"]
fetched_at: "2026-12-26T15:46:53.766885+00:00"
---

# OpenSakura

## 出来ること

- READMEによると、ブラウザーでマイク入力またはテキスト入力を使い、会話に応じてThree.js上のVRMアバターを動かす。音声認識にはMekaHime-modified SenseVoiceSmall、音声合成にはMekaHime build of GPT-SoVITSを使い、会話モデルはOpenRouterまたはOllamaから選べる。感情状態、好感度、ユーザーごとの記憶、26種類のモーションもREADMEに記載されている。Discord bot modeはpendingとされている。

## 目的・背景

- MekaHimeの最初のcompanion prototypeとして公開されたプロジェクト。READMEはlegacy prototypeであり、MekaHimeの最新技術を代表するものではないと説明している。

## 依存関係

- README記載の構成要素は、FastAPIのバックエンド、ブラウザーとWebGL、Three.js、VRMアバター、ローカル音声認識・音声合成サービス。会話モデルにはOpenRouterのAPIキーまたはOllamaとモデルが必要。音声サービスのセットアップにはGPT-SoVITSと音声モデルを導入するスクリプトが用意されている。

## 実行条件

- READMEでは、バックエンドにPython 3.11以降を要求。音声サーバーはPython 3.11または3.12。音声機能にはNVIDIA GPUが必要で、Windows 10/11を案内し、LinuxとApple SiliconのmacOSは動作するはずだが未テストとしている。テキストのみの実行はPython 3.11以降とWebGL対応ブラウザーがあればGPU不要で、macOS/Linuxにも言及がある。作者の推奨構成は、完全ローカルでRTX・VRAM 16 GB、RAM 16 GB、約20 GBの空き容量、半ローカルでVRAM 6 GB、RAM 16 GB、約15 GBの空き容量。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのWindows向け手順では、Python 3.11とGitを用意し、`git clone https://github.com/zeekk0/OpenSakura.git`の後に`powershell -ExecutionPolicy Bypass -File scripts\setup_windows.ps1`、`python scripts\setup_tts.py`を実行して音声機能をセットアップする。会話モデルはOpenRouterのアカウント・APIキーを設定するか、Ollamaを導入して`ollama pull qwen3:8b`（VRAM 8–12 GBの場合は`qwen3:4b`）を実行する。最後に`.venv\Scripts\python launch.py --check`で確認し、`Start_OpenSakura.bat`を起動する。

## 変更履歴

- 2026-12-26: 初回登録
