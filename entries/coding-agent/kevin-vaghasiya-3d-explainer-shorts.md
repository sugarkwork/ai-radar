---
name: "3D Explainer Shorts"
genre: "coding-agent"
url: "https://github.com/kevin-vaghasiya/3d-explainer-shorts"
repo: "kevin-vaghasiya/3d-explainer-shorts"
license: "unknown"
stars: 16
language: "Python"
created: "2026-12-12"
updated: "2026-12-13"
forks: 6
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 10853
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはGitHub API上でunknownです。READMEは同梱MontserratフォントのSIL Open Font Licenseに触れていますが、これはプロジェクト全体のライセンスを示すものではありません。README記載のデモ実行条件・テスト環境は作者の説明で、独立した実行検証ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132634241444036662"]
fetched_at: "2026-12-26T11:52:58.238397+00:00"
---

# 3D Explainer Shorts

## 出来ること

- Claude CodeまたはCodex向けのスキルとして、台本作成、Blenderアニメーション、音声制作、単語単位の字幕、書き出し確認を含む縦型3D解説動画の制作ワークフローを案内します。READMEにはYouTube Shorts、Reels、TikTok、X向けとあります。ローカルKokoroによる英語ナレーション、またはアカウントを使うElevenLabsを選べます。字幕のグルーピングは再レンダリングなしで変更でき、字幕処理は完成済み音声を保持すると説明されています。

## 目的・背景

- 縦型の3D解説動画を制作するためのPythonプロジェクトです。新しい題材では、エージェントが台本に合わせたBlenderシーンビルダーを作成する、とREADMEに記載されています。

## 依存関係

- README記載の完全なローカルワークフローの推奨Python版は3.10〜3.12です。字幕描画にはFreeType付きPillow、Blender 4.2以降、FFmpeg（libx264）およびPATH上のffprobeが必要です。ローカル音声にはKokoro、英語データ、モデルと音声の重みの初回ダウンロードが必要です。ElevenLabsを使う場合は環境変数ELEVENLABS_API_KEYとVOICE_IDを設定します。

## 実行条件

- READMEの例では、Pillow 10以降とkokoro 0.9.4をインストールし、spaCyのen_core_web_smを取得してから、台本確認、音声生成、ショットリスト作成、Blenderシーン生成、動画ミックス、字幕付け、書き出し確認を順に実行します。Blenderの例は5.2.2でテストしたとREADMEに記載されています。Blenderがシェルから見つからない場合は実行ファイルのフルパスを使うよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Run the cutaway demo」にある順序で、依存関係を用意し、`assets/floating_house.md`を`--demo`付きで確認します。続けて`kokoro_tts.py`で音声とアラインメントを作り、`build_shotlist.py`でショット一覧を生成します。`blender_setup_scene.py`にデモ用ビルダーを渡してシーンを作成し、`mix_final.py`、`caption_video.py`、`verify_export.py`を順に実行します。タイミングやショット数を変えるときは新しいビルドディレクトリを使うようREADMEに記載されています。

## 変更履歴

- 2026-12-26: 初回登録
