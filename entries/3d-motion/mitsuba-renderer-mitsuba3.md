---
name: "Mitsuba Renderer 3"
genre: "3d-motion"
url: "https://github.com/mitsuba-renderer/mitsuba3"
repo: "mitsuba-renderer/mitsuba3"
license: "unknown"
stars: 3026
language: "C++"
created: "2021-04-28"
updated: "2026-12-08"
forks: 386
open_issues: 154
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 87
size_kb: 30349
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは取得済みの測定データでunknown。READMEだけではライセンスを確認できない。投稿にあるOpus 5.5向けスキルとしての提供形態も確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/0xclayo/status/2119392561903145444"]
fetched_at: "2026-12-12T07:44:01.990390+00:00"
---

# Mitsuba Renderer 3

## 出来ること

- Mitsuba 3は、前方・逆方向の光輸送シミュレーションを行う研究向けレンダリングシステム。材質や光源、レンダリングアルゴリズムなどの機能をプラグインで提供する。READMEによると、RGB・スペクトル・偏光のレンダリングや、入力パラメーターに対する微分計算に対応する。

## 目的・背景

- EPFLで開発されたレンダリングシステム。READMEでは、研究やコンピューターグラフィックスなどでの実験を想定し、Pythonから材質・テクスチャ・レンダリングアルゴリズムを開発できると説明している。投稿の「Opus 5.5向けスキル」という位置づけはREADMEでは確認できない。

## 依存関係

- Python 3.10以上。GPU計算にはNVIDIAドライバー535以上、CPUのベクトル化・並列計算にはLLVM 18以上が任意要件としてREADMEに記載されている。

## 実行条件

- Linux x86_64、macOS aarch64/x86_64、Windows x86_64でテスト済みとREADMEに記載。PyPIのバイナリwheelを使う場合、README記載のコマンドは `pip install mitsuba`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのPython例では、`import mitsuba as mi`、`mi.set_variant('scalar_rgb')`、`mi.load_dict(mi.cornell_box())` でシーンを用意し、`mi.render(scene)` でレンダリング、`mi.Bitmap(img).write('cbox.exr')` でEXRファイルに保存する。

## 変更履歴

- 2026-12-12: 初回登録
