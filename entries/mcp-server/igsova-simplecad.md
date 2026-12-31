---
name: "SimpleCAD"
genre: "mcp-server"
url: "https://github.com/igsova/SimpleCAD"
repo: "igsova/SimpleCAD"
license: "MIT"
stars: 68
language: "Python"
created: "2026-10-20"
updated: "2026-12-24"
forks: 5
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 49
size_kb: 35888
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるMCPの「77 tools」という数はREADMEで確認できない。Windowsでは未テストとREADMEに記載されている。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/hsianghui/status/2138073602331435438"]
fetched_at: "2026-12-31T09:56:51.450918+00:00"
---

# SimpleCAD

## 出来ること

- FreeCAD用の直接モデリングワークベンチ。線、矩形、円などを描いて押し出し、面やエッジを直接編集できる。READMEには、分割、オフセット、角の丸め、変形、ロフト、スイープ、配列、ミラーなどの編集機能と、STLメッシュの分割・変形・領域編集、メッシュをCAD形状にする機能が記載されている。ローカルMCPサーバーからAIクライアントで開いているモデルを確認・編集する機能も説明されている。

## 目的・背景

- スケッチ、拘束、フィーチャーツリーを管理せず、形状を直接作成・編集することを目的とする。結果は通常のFreeCAD PartおよびMeshオブジェクトとして保存され、SimpleCADなしでも開けるとREADMEに記載されている。

## 依存関係

- FreeCAD 1.1以降が必要。READMEによると、FreeCADの通常のインストーラーにはPython、OpenCascade、Qt、Coin、NumPy、SciPyが含まれる。LinuxディストリビューションのFreeCADパッケージではNumPyとSciPyの追加インストールが必要な場合がある。

## 実行条件

- macOSで開発・使用され、Linuxでは自動テストが実行されている。Windowsは未テスト。MCP接続はFreeCAD内から起動し、READMEでは127.0.0.1のみで待ち受け、起動ごとに新しい秘密トークンを要求すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- FreeCADの設定からAddon ManagerのCustom repositoriesに https://github.com/igsova/SimpleCAD をmainブランチで登録し、SimpleCADをインストールしてFreeCADを再起動する。ワークベンチ一覧からSimpleCADを選択。矩形ツールで角を指定し、Tabを押して幅と高さを入力してEnter。Push/Pullで面を選択し、Tabから押し出し寸法を入力してEnter。

## 変更履歴

- 2026-12-31: 初回登録
