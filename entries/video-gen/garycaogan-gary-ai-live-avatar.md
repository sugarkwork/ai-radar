---
name: "Gary AI 实时直播间"
genre: "video-gen"
url: "https://github.com/garycaogan/gary-ai-live-avatar"
repo: "garycaogan/gary-ai-live-avatar"
license: "MIT"
stars: 760
language: "Python"
created: "2026-10-19"
updated: "2026-11-16"
forks: 180
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 246
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は歌唱と带货を対応機能として挙げていますが、READMEは両方を未対応として明記しています。背景変更・道具利用は既定で無効と説明されていますが、READMEには私的テスト向けの有効化設定も記載されているため、未対応とは扱いません。READMEにない点歌・自動録画・複数平台の弾幕取り込みは、記載がないことだけでは反証としません。 Viduの料金はREADME記載値で、公式料金表とは照合していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/aehyok/status/2125104363798671844"]
fetched_at: "2026-12-27T23:15:56.132699+00:00"
---

# Gary AI 实时直播间

## 出来ること

- 作者のREADMEでは、弾幕をフィルタリングして順番に処理し、会話、衣装変更、小さな動作などに振り分けるライブ配信制御プロジェクトと説明されています。画面・音声・応答の生成はVidu S2のリアルタイムデジタルヒューマンが担当し、このリポジトリは弾幕処理、キャラクターと衣装管理、配信画面のオーバーレイ、ローカル作業画面、OBS連携や配信を扱います。README記載の機能は、チャット応答、事前登録した衣装への変更、投げキッス・手振り・瞬きなどの小さな動作、無応答時の話題プールによるトーク、低俗・誘導コメントのフィルタリングです。Viduを呼び出さずにフィルタリング、キュー、字幕表示を確認する空跑モードと、ローカル模擬Viduで制御フローを通す開発用モックも記載されています。

## 目的・背景

- READMEによると、作者自身のキャラクター資産を使ったAIリアルタイム配信のテスト用プロジェクトです。作者がテストに使ったキャラクター画像、設定、音声、素材はリポジトリに含まれず、利用者は自分の素材を用意します。背景変更と道具利用は既定で無効です。READMEでは、衣装変更は衣装一式を含む写真でセッションを再開する方式、背景変更や道具利用は配信中の画面を参照画像に沿って再生成する方式と説明されています。作者は公開テストで背景変更を続けた際に衣服が崩れたと報告しています。

## 依存関係

- README記載の必須要件はVidu開放平台のAPIキーとアカウント内のポイント、Python 3.11以上、libx264とAACを含むffmpegです。任意要件として、画像・衣装・道具・背景の生成や音声クローン用のEvolink APIキー、OBS 30以上、内蔵配信を使う場合のYouTube配信キーが挙げられています。画面用の阿里云RTCウェブSDKは公式CDNから取得・検証する手順が記載されています。

## 実行条件

- READMEではmacOSまたはLinux、Python 3.11以上（作者の環境は3.13）を要件としています。リポジトリをcloneし、仮想環境を作成してrequirements.txtをインストール、tools/fetch_vendor.shを実行し、config.example.jsonをconfig.jsonへコピーしてserver.pyを起動する手順です。サービスはローカルホストのみで待ち受けます。OBSと連携する場合は同じコンピューター上での利用が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに示された基本手順は、リポジトリをcloneし、Python仮想環境を作成してrequirements.txtをインストール、tools/fetch_vendor.shで画面用SDKを取得・検証し、config.example.jsonをコピーして設定後、.venv/bin/python server.pyを起動する流れです。支出なしで制御画面を確認する場合は、ライブ画面の空跑モードを使います。READMEにはキャラクター画像の登録、人物設定、衣装写真、音声選択、動作キーワード設定、OBS接続、抖音用OBSシーン設定の手順もあります。

## 変更履歴

- 2026-12-27: 初回登録
