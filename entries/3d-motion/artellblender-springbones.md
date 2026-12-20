---
name: "Spring Bones"
genre: "3d-motion"
url: "https://github.com/artellblender/springbones"
repo: "artellblender/springbones"
license: "unknown"
stars: 839
language: "Python"
created: "2019-09-12"
updated: "2026-03-29"
forks: 133
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 567
archived: false
flags: ["unverified"]
risk_notes: "READMEはalpha段階のproof of conceptで、production readyではなく、バグの可能性がありサポートも保証されないと記載しています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/0xKense1/status/2134300535754805653"]
fetched_at: "2026-12-20T07:27:22.933810+00:00"
---

# Spring Bones

## 出来ること

- Blenderアドオンとして、ボーンの位置や回転にバネ状の動的効果を加えます。親ボーンを動かすと子ボーンが弾むように動くとREADMEは説明しています。

## 目的・背景

- ボーンにspring/bouncyな動きを加えるためのアドオンです。READMEでは初期段階の試作として説明されています。

## 依存関係

- READMEに記載された実行環境はBlender 2.8です。

## 実行条件

- `spring_bones.py`をBlender 2.8にインストールし、Pose ModeでBone tools右側の「Spring Bones」パネルを使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pose Modeで対象の子ボーンを選び、「Enable Bone」で有効化します。Bouncy、Speed、collisionなどのパラメーターを調整し、「Start」で対話的に開始します。フレーム変更時だけ有効にする場合は「Start - Animation Mode」を選びます。ベイクはF3で「bake」を検索し、NLA Bakeを実行します。

## 変更履歴

- 2026-12-20: 初回登録
