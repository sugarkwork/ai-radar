---
name: "CinoLib"
genre: "other"
url: "https://github.com/mlivesu/cinolib"
repo: "mlivesu/cinolib"
stars: 1122
forks: 118
open_issues: 1
size_kb: 41062
language: "C++"
created: "2017-08-16"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2131877370693058864"]
fetched_at: "2026-12-27T07:32:24.310244+00:00"
---

# CinoLib

## 出来ること

- 三角形・四角形・一般ポリゴンの表面メッシュと、四面体・六面体・一般多面体のボリュームメッシュを扱う。共通基底クラスを使い、複数のメッシュ型に対して共通のアルゴリズムを実装できるとREADMEに記載。OpenGLによる表示やImGuiのGUI例も掲載されている。

## 目的・背景

- コンピューターグラフィックスや形状処理の研究者が、アルゴリズムや技術のソフトウェア試作を素早く作る用途を想定。READMEは汎用性と引き換えに、場合によっては他ライブラリより効率がやや低くなることがあると説明している。

## 依存関係

- ヘッダーオンリーで、READMEでは必要なヘッダーをC++アプリに含める方法を案内。CMake設定で機能別の依存関係を有効にでき、例として描画用のOpenGL・GLFW・ImGui、三角形分割用Triangle、四面体化用TetGenなどを挙げている。

## 実行条件

- C++プロジェクトで利用する。READMEのサンプルはCMake 3.2以上を指定し、CMakeとmakeでビルドする手順を示す。描画機能ではGLFWを使い、設定スクリプトが依存関係を自動で取得・インストールするとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、必要なヘッダーをアプリに含めること。小規模なプロジェクトではコンパイラにライブラリの場所を`-I`で指定し、複雑な構成ではCMakeの利用を推奨している。描画サンプルでは`CINOLIB_USES_OPENGL_GLFW_IMGUI`を有効にして`find_package(cinolib REQUIRED)`と`target_link_libraries(... cinolib)`を設定し、ビルドディレクトリでCMakeとmakeを実行する。

## 変更履歴

- 2026-12-27: 初回登録
