---
name: "Gemini 猫娘 Live2D 桌宠"
genre: "other"
url: "https://github.com/Darssal/gemini-catgirl-live2d"
repo: "Darssal/gemini-catgirl-live2d"
license: "MIT"
stars: 4
language: "JavaScript"
created: "2026-12-26"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 8978
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・実装説明は作者による記述で、独立した動作確認はありません。角色素材は機能デモと個人学習・交流用とされ、素材自体の再配布や商用利用条件はREADMEから確認できません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138273908524478967"]
fetched_at: "2026-12-31T04:01:50.199803+00:00"
---

# Gemini 猫娘 Live2D 桌宠

## 出来ること

- READMEによると、23枚の透明レイヤーと2枚の裁剪マスクをWebGL2で表示し、眼球追跡、表情・口型変形、物理鎖による髪や尾などの揺れを扱います。ブラウザ作業台では各レイヤーの表示切り替え、パラメーター調整、爆発分解表示、三角メッシュのワイヤーフレーム確認ができます。Windowsデスクトップ版は透明領域のクリック透過、カーソル追跡、マイク入力による口型同期などを備えると作者が説明しています。これらの機能説明はREADME記載に基づき、独立検証はありません。

## 目的・背景

- READMEでは、分割したキャラクター画像を用いたWebGL2表示器と、Windows上で動作する透明デスクトップキャラクターを提供するプロジェクトとして紹介されています。自作キャラクターへ差し替える場合は、指定のレイヤー命名に合わせて透明PNGを置き換え、エンジン内の顔パーツのアンカー座標を調整する方法が説明されています。

## 依存関係

- Windowsデスクトップ版はPython 3.10以上とPySide6が必要とREADMEに記載されています。ブラウザ版はフロントエンドフレームワークやビルドツールを使わず、静的HTTPサーバーで実行する手順が示されています。

## 実行条件

- デスクトップ版の環境条件はWindows 10または11、Python 3.10以上です。ブラウザ版は静的HTTPサーバーを起動してページを開く方法が記載されています。READMEはブラウザ版の具体的なブラウザー対応範囲を明示していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デスクトップ版はリポジトリのルートで `pip install -r requirements.txt` を実行し、続けて `python desktop_pet.py` を起動します。ブラウザ版は `python -m http.server 8765` で静的サーバーを起動し、ブラウザーで作業台を開きます。

## 変更履歴

- 2026-12-31: 初回登録
