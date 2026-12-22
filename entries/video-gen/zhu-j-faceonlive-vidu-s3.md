---
name: "Vidu S3 Avatar"
genre: "video-gen"
url: "https://github.com/zhu-j-faceonlive/Vidu-S3"
repo: "zhu-j-faceonlive/Vidu-S3"
license: "unknown"
stars: 127
language: "Python"
created: "2026-12-20"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 52887
archived: false
flags: ["unverified"]
risk_notes: "READMEはコミュニティライセンスに収益条件と地域制限があると述べていますが、添付本文にライセンス条文が含まれず、具体的な条件は確認できません。利用前に公式リポジトリのLICENSEで確認してください。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135214653857034511"]
fetched_at: "2026-12-22T08:44:09.295464+00:00"
---

# Vidu S3 Avatar

## 出来ること

- READMEでは、1枚の人物画像と音声から、口の動き・表情・体の動きを含む動画を生成し、テキスト指示や最大3枚の参照画像で動作や見た目を指定できると説明されています。READMEは編集機能やリアルタイム機能にも触れていますが、このコミュニティ分岐が重視する利用経路は、GPUを手元に置かず公開Space経由でAvatar Miniを呼び出す方法です。これらはREADMEの説明であり、独立した性能評価ではありません。

## 目的・背景

- 公式READMEは、このリポジトリを非公式コミュニティ分岐と明記し、公開Hugging Face SpaceをブラウザーまたはAPIから利用するための導線をまとめています。

## 依存関係

- READMEのPython最短手順では `gradio_client` をインストールします。例では `Client` と `handle_file` を使います。

## 実行条件

- README記載の公開Space経由の手順では、利用者側のGPUやモデル重みのダウンロードは不要です。デモAPIは共有のベストエフォートサービスで、Avatar Miniのみ、動画は1〜10秒です。匿名利用には日ごとの実行回数制限があり、送信ファイルはSpaceにアップロードされます。READMEは匿名枠が数本程度で、作者のテストでは短い動画4本の後に上限へ達したと述べています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `pip install gradio_client` を実行し、Pythonで `from gradio_client import Client, handle_file` を読み込みます。`client = Client("hugging-apps/vidu-s3-avatar")` を作り、`client.predict(image=handle_file("portrait.png"), audio=handle_file("speech.wav"), prompt="A woman in a blue sweater talks to the camera with a warm smile.", duration=6, seed=42, api_name="/generate")` を呼び出します。READMEの例では戻り値を `video_path` として受け取り、24 fpsのMP4と説明しています。これはREADME掲載の手順であり、ここでは実行確認していません。

## 変更履歴

- 2026-12-22: 初回登録
