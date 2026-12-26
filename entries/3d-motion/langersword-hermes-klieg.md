---
name: "Klieg"
genre: "3d-motion"
url: "https://github.com/LangerSword/hermes-klieg"
repo: "LangerSword/hermes-klieg"
license: "MIT"
stars: 9
language: "Python"
created: "2026-11-17"
updated: "2026-11-19"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 52
size_kb: 79551
archived: false
flags: ["unverified"]
risk_notes: "README記載の実行結果は作者による報告で、独立実測ではありません。GUIアドオンはテスト対象外です。ライブブリッジはBlenderのみ対応し、Houdini・Nuke・After Effectsには各自のプロトコルが必要です。モーションのレンダーとプレビューには playwright と Chromium headless shell が必要です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124352205700346355"]
fetched_at: "2026-12-26T20:27:53.208799+00:00"
---

# Klieg

## 出来ること

- Hermes向けのモーションデザインツール群。シーン仕様、HTML+GSAP、またはテンプレートから2Dアニメーションを作り、MP4/GIFにレンダーできます。テンプレートにはタイトル表示、ローワーサード、キネティック引用、ロゴ演出があります。フレーム単位のプレビュー、ジョブの状態確認・検証、色設定の記録、生成物のハッシュ記録と差分確認、フレーム列の各種ゲート検査もREADMEに記載されています。

## 目的・背景

- READMEは、Hermesがアニメーションを記述し、Kliegが制作・レンダーを実行する構成として説明しています。レンダーをジョブとして切り離してログを残し、終了コードではなく生成ファイルとフレーム数を確認する設計です。生成物の由来と後からの変更をハッシュで確認する台帳機能も記載されています。これらの機能説明はREADME上の記述です。

## 依存関係

- モーションのレンダーとプレビューには、レンダー用Python環境の playwright と Chromium headless shell が必要です。Blender連携では、BlenderがPATH上の最初の python3 からPythonライブラリを探すため、pyenvやcondaのPATH項目があると問題になる場合があるとREADMEにあります。numpy/Pillowは一部ゲート検査で使われ、テストは未導入時にスキップ可能と記載されています。

## 実行条件

- READMEの最短導入例は、リポジトリを `~/.hermes/plugins/klieg` にcloneし、`hermes plugins enable klieg` を実行して新しいセッションを開始する手順です。その後 `klieg_probe` で利用可能なホストを確認します。Blenderを使う場合、READMEは `PATH=/usr/bin:/bin` で実行するよう案内しています。ライブブリッジの対応はBlenderのみと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/LangerSword/hermes-klieg ~/.hermes/plugins/klieg` を実行します。
2. `hermes plugins enable klieg` を実行し、新しいセッションを開始します。
3. `klieg_probe` でホストを確認します。
4. `klieg_motion action=templates` でテンプレートを確認し、例として `action=render template=title-reveal params={"word":"KLIEG"} out=clip.mp4` でレンダーします。
5. `klieg_jobs` でジョブを確認し、`verify` で生成物を検証します。

## 変更履歴

- 2026-12-26: 初回登録
