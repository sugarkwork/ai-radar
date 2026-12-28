---
name: "开口 Kaikou"
genre: "tts-audio"
url: "https://github.com/syydaniel/kaikou"
repo: "syydaniel/kaikou"
license: "unknown"
stars: 135
language: "Python"
created: "2026-11-11"
updated: "2026-12-22"
forks: 18
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 5
size_kb: 1295
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明と作者による体験・評価は独立した動作検証ではない。README記載ではApple Silicon搭載Macが必要。利用前に各音声モデルの最新ライセンス条件を確認するよう作者が案内している。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/achxvi/status/2137571782639099968"]
fetched_at: "2026-12-28T17:18:40.382126+00:00"
---

# 开口 Kaikou

## 出来ること

- 自分の声をクローンして動画用のナレーションを作成する。READMEでは、録音、読み上げ文の確認、参考音声の選別、音声への効果付けなどの工程を案内すると説明している。空谷の残響、古いラジオ、水中の声のような音響効果もコマンドで適用できるとしている。

## 目的・背景

- 作者は、短い録音とAI生成原稿だけで作った音声にAIらしさが残った経験をもとに、録音環境の確認、読み上げの聞き取り照合、複数の話し方の録音と選別、原稿の調整を勧めている。これらはREADMEに記された作者の経験と助言で、独立した品質評価ではない。

## 依存関係

- READMEの導入例ではuvとffmpegを先に用意し、Python 3.12の仮想環境を作って`tools/requirements.txt`から依存パッケージを導入する。音声モデルの実行にはmlx-audioを使うと説明している。

## 実行条件

- README記載では、現在の実行対象はApple Silicon搭載Mac。モデルはQwen3-TTS、VoxCPM1.5、LongCat-AudioDiT。作者は約20分の録音を準備するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvとffmpegを用意し、`curl -fsSL https://raw.githubusercontent.com/syydaniel/skills/main/install.sh | bash -s -- kaikou`でインストール。続けて`cd ~/.claude/skills/kaikou`、`uv venv --python 3.12 .venv`、`uv pip install --python .venv/bin/python -r tools/requirements.txt`、`.venv/bin/python tools/doctor.py`を実行する。READMEは、準備後にAIアシスタントへ「用开口，帮我用自己的声音配这段旁白」と依頼して開始する手順を示している。

## 変更履歴

- 2026-12-28: 初回登録
