---
name: "Stickman AI Video Generator"
genre: "video-gen"
url: "https://github.com/white-shadow-hash/Stickmen"
flags: ["unverified"]
risk_notes: "ライセンスの具体的な名称・条件は確認できない。対応 OS と日本語入力の対応範囲は不明。 GitHub APIでライセンスを確認できていません。"
repo: "white-shadow-hash/Stickmen"
stars: 16
forks: 5
open_issues: 0
size_kb: 838
language: "Python"
created: "2026-10-26"
updated: "2026-10-26"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2133721153546097117"]
fetched_at: "2026-12-25T01:32:32.688772+00:00"
---

# Stickman AI Video Generator

## 出来ること

- README によると、2D の10関節を三角関数で計算し、歩く・走る・手を振るなどの動作と表情を描画する。Pillow と OpenCV で 720p・24 FPS の MP4 を生成する。

## 目的・背景

- 自然言語のプロンプトを Ollama 経由で構造化された SceneSpec JSON に変換し、Pydantic で検証してアニメーションを描画する構成。Ollama が停止している場合は HTTP 503 を返すと README は説明している。

## 依存関係

- README に記載された構成要素は FastAPI、Pydantic、Pillow、OpenCV。AI シーン計画にはローカルの Ollama と llama3.2 を使用する。テストには pytest を使用する。

## 実行条件

- Python と依存パッケージが必要。ライブ AI シーン計画には Ollama を起動する。Python のバージョンと対応 OS は README に明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `python -m pip install -r backend/requirements.txt` で依存関係を導入する。
2. `python -m uvicorn backend.app.main:app --reload --port 8000` で起動する。
3. AI 計画を使う場合は `ollama run llama3.2` を実行する。
4. Web UI で題材を入力し、Plan Scene with AI (JSON) または Generate Full AI Video (Ollama) を選ぶ。

## 変更履歴

- 2026-12-25: 初回登録
