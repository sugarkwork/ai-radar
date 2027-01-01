---
name: "Irodori-Onkyo-Kantoku（彩り音響監督）"
genre: "tts-audio"
url: "https://github.com/Poyo-Yon/Irodori-Onkyo-Kantoku"
repo: "Poyo-Yon/Irodori-Onkyo-Kantoku"
license: "MIT"
stars: 8
language: "Python"
created: "2027-01-01"
updated: "2027-01-01"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 4053
archived: false
flags: ["unverified"]
risk_notes: "作者はWindows 11・Python 3.12・CPU版PyTorchで動作確認したと記載。モデルの評価と制約、出力品質の独立検証はこのREADMEから確認できない。音声合成には別途Irodori-TTSが必要。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ren_ai_coach/status/2139016048947183670"]
fetched_at: "2027-01-01T18:32:22.809925+00:00"
---

# Irodori-Onkyo-Kantoku（彩り音響監督）

## 出来ること

- 直前の発言と読み上げる日本語セリフを受け取り、セリフ本文を変えずに声の調子や息づかいを指定するIrodori TTS用タグを挿入する。タグ判定は日本語DistilBERTで行い、インストール後は外部APIやLLMなしでCPUオフライン処理できるとREADMEに記載。音声合成には別途Irodori-TTSが必要。

## 目的・背景

- 会話の直前の発言を踏まえて、同じセリフを異なる演技タグ付きでIrodori TTSに渡せるようにする補助ツール。READMEでは、直前の発言を読み上げず、タグ付きの返答文字列だけを音声合成に渡す例を示している。

## 依存関係

- READMEの導入例はPython 3.12（64ビット）、PyTorch 2.9.1 CPU版。初回導入時にPyTorchや日本語辞書などを取得すると記載。音声合成には別途Irodori-TTSが必要。その他の依存パッケージの一覧は添付READMEから確認できない。

## 実行条件

- READMEではWindows 11、Python 3.12、CPU版PyTorchで動作確認したと作者が記載。外部APIやLLMを使わずCPUでオフライン処理できるとの説明もある。入力は文脈と特殊トークンを含め512トークン以内。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PowerShellでPython 3.12の仮想環境を作成し、pipを更新、PyTorch 2.9.1 CPU版を導入して、README記載のv0.1.0 wheelをインストールする。実行例: `\.venv\Scripts\python.exe -m irodori_acting --context "チケット、当たったよ！" "本当に？"`。READMEの出力例は `[excited]本当に？`。

## 変更履歴

- 2027-01-01: 初回登録
