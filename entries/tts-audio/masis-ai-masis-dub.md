---
name: "masis-dub"
genre: "tts-audio"
url: "https://github.com/masis-ai/masis-dub"
repo: "masis-ai/masis-dub"
license: "Apache-2.0"
stars: 46
language: "Python"
created: "2026-12-12"
updated: "2026-12-15"
forks: 5
open_issues: 0
commits_30d: 36
commit_cadence: "daily"
commits_90d: 36
size_kb: 17174
archived: false
flags: ["unverified"]
risk_notes: "READMEの添付本文が「Models and licences」節の途中で切れているため、後続のモデル条件は未確認。README記載の処理速度や対応機能は作者の説明で、独立実測ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Machinedelusion/status/2133043689429897412"]
fetched_at: "2026-12-26T05:53:19.845827+00:00"
---

# masis-dub

## 出来ること

- 動画から台詞と背景音を分離し、単語ごとの時刻を含めて文字起こしする。台詞を翻訳し、元の話者の音声を参照して各行を音声合成し、元の長さに合わせて映像へミックスする。翻訳はClaude、OpenAI、Claude Code CLI、またはOpenAI互換のローカルモデルを選べる。音声モデルはOmniVoiceまたはQwen3を選択可能。

## 目的・背景

- 動画を別の言語に吹き替え、元の俳優の声を保つことを目的としているとREADMEは説明している。

## 依存関係

- README記載の構成要素は、音源分離用Mel-Band RoFormer、文字起こし用faster-whisper large-v3、話者クラスタリング用ECAPA、選択した翻訳サービスまたはローカルモデル、選択した音声モデル、ffmpeg。インストーラーはuvでPython環境を作り、モデル約6 GBを初回実行時に取得すると記載。

## 実行条件

- READMEではPython 3.10〜3.12と任意のOSでpip導入できるとしている。NVIDIA GPU、Linux上のAMD GPU（ROCm）、Apple Silicon、CPUのみでの実行方法に言及がある。AMD Windowsは未対応と記載。翻訳APIを使う場合は各サービスのAPIキーが必要で、Claude Code CLIまたはローカルモデルも選択可能。OmniVoiceのモデルライセンスはCC BY-NC（非商用のみ）、Qwen3はApache-2.0とREADMEに記載されている。

対応言語: 音声モデルOmniVoiceはREADME記載で600以上の言語、Qwen3は英語・中国語・日本語・韓国語・ドイツ語・フランス語・ロシア語・ポルトガル語・スペイン語・イタリア語。（出典: https://github.com/masis-ai/masis-dub）
日本語対応: Qwen3音声モデルの対応言語一覧に日本語（ja）が含まれる。OmniVoiceは600以上の言語とされるが、添付README範囲に個別言語一覧はない。（出典: https://github.com/masis-ai/masis-dub）

## 最短手順

- READMEの例: `masis-dub episode.mkv --lang es`。Web画面を使う場合は `masis-dub-web` を実行し、動画と言語を選んで吹替を開始する。

## 変更履歴

- 2026-12-26: 初回登録
