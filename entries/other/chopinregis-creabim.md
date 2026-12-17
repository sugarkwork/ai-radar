---
name: "CreaBIM"
genre: "other"
url: "https://github.com/chopinregis/CreaBIM"
repo: "chopinregis/CreaBIM"
license: "GPL-3.0"
stars: 227
language: "Rust"
created: "2026-11-10"
updated: "2026-12-13"
forks: 33
open_issues: 56
commits_30d: 59
commit_cadence: "daily"
commits_90d: 100
size_kb: 253794
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はBlenderとFreeCADのファイルがソース保存時に再読み込みされると述べるが、READMEが明記するのはBlender向けglTF出力とFreeCAD文書の出力であり、保存時の再読み込みは確認できない。投稿はサブスクリプションなしと述べるが、READMEの抜粋から料金・利用条件の詳細は確認できない。 投稿は「無料・オープンソース」と述べる一方、公式READMEはGPL-3.0と明記している。READMEによればmacOS版は未署名・未公証で、初回起動時に「Open Anyway」が必要。READMEのステータス表記は「1.2。試用向けで、本番業務向けではない」。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/dextune/status/2121785261574979682"]
fetched_at: "2026-12-17T02:37:26.923612+00:00"
---

# CreaBIM

## 出来ること

- 公式READMEによると、単一の建物モデルから平面・断面・立面・シート・数量表・IFCを作成し、モデルの編集を各ビューに反映する。SVG平面図、ベクターPDFシート、CSV/XLSXのスケジュールと数量表、IFC4、Blender向けglTF、FreeCAD文書の出力を案内している。投稿者は材料・アセンブリ層ごとの数量集計、材料単価とExcel出力、Blender/FreeCADファイルの再読み込みを述べている。

## 目的・背景

- 公式READMEは、設計モデルと図面作成の間にある手作業の引き継ぎを減らし、一つのモデルを各図面・表・出力の基準にする構想を説明している。README記載のステータスは「試用向けで、本番業務向けではない」。

## 依存関係

- ソースから実行する場合、公式READMEは安定版Rustを案内している。Linuxでは配布形式によりGTK 3、WebKitGTK 4.1が必要。Fedora/RHEL向けRPMはx86-64かつglibc 2.35以降の条件が記載されている。

## 実行条件

- 公式READMEはWindowsとLinuxのx64向け配布を掲示し、macOS向けuniversal DMGも案内している。Windowsはsetup.exeまたはportable zip、Ubuntuはdeb、Fedora/RHEL 10はrpm、その他のLinuxはtar.gzから起動する手順がある。ソースからは `cargo run --release -p creabim-app`。macOS版は未署名・未公証で、初回起動時にシステム設定から「Open Anyway」を選ぶ必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの案内に従い、利用OSに対応する配布物を公式GitHub Releasesから入手する。Windowsはsetup.exeを実行、Ubuntuは `sudo apt install ./CreaBIM-*-linux-x64.deb`、Fedora/RHEL 10は `sudo dnf install ./CreaBIM-*-linux-x64.rpm`。その他のLinuxはtar.gzを展開して `./creabim` を実行する。ソース実行はRust stableを用意し `cargo run --release -p creabim-app`。

## 変更履歴

- 2026-12-17: 初回登録
