---
name: "Herdway"
genre: "coding-agent"
url: "https://github.com/Kilbex/Herdway"
repo: "Kilbex/Herdway"
license: "MIT"
stars: 20
language: "Swift"
created: "2026-12-18"
updated: "2026-12-21"
forks: 0
open_issues: 0
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 17
size_kb: 13156
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はHerdwayをローカルの読み取り専用セッション索引と説明するが、READMEには設定変更、Work Notes、Project Memory、編集バックアップなど、読み取り専用ではない機能が記載されている。 READMEの画面例は合成データです。エージェントごとに対応範囲が異なり、Cursorデスクトップ履歴では会話検索に対応する一方、クォータ表示とTerminal再開コマンドには非対応とREADMEに記載されています。個別環境での動作や実用性は未確認です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134998227116253425"]
fetched_at: "2026-12-22T07:33:12.116872+00:00"
---

# Herdway

## 出来ること

- 公式READMEによると、Claude Code、Codex、Antigravity、Cursor、OpenCode、Copilot CLIがMacに保存する記録を読み込み、プロジェクト横断で会話を検索できます。未完了の変更や現在のGit状態、クォータ、セットアップ上の問題などを確認し、対応するセッションから別のエージェントへ引き継ぐ機能もあります。エージェントやバージョンによって対応範囲は異なります。READMEはCursorデスクトップ履歴について、会話検索には対応するがクォータ表示とTerminal再開コマンドには非対応と説明しています。

## 目的・背景

- 作業中のエージェントが利用上限などで止まったとき、変更されたファイルや未実行の確認項目を把握し、別のエージェントに作業を引き継ぐ用途をREADMEが紹介しています。投稿の「ローカル読み取り専用」という説明はREADMEの記載と一致しません。READMEには設定変更、Work Notes、バックアップなどの機能も記載されています。

## 依存関係

- ソースからビルドする場合、Git、Python 3.11以降（python3として利用可能）、Xcode 27.1が必要とREADMEに記載されています。相対パス参照のため、Herdway、MemoPier、MCPTare、QuotaPierの4リポジトリを同じ親ディレクトリにcloneします。

## 実行条件

- macOS 14.5以降。READMEのビルド手順はXcode 27.1を使用します。READMEでは、配布・公証済みアプリではなく、チェックアウト内にad-hoc署名のアプリを生成する手順を案内しています。

対応言語: HerdwayのUI対応言語は英語、中国語（簡体字・繁体字）、日本語、韓国語、スペイン語、フランス語、ドイツ語。これはUIのローカライズ対応であり、検索対象となる会話の言語対応を示す情報ではない。（出典: https://github.com/Kilbex/Herdway）
日本語対応: UIは日本語（ja）に対応。会話検索・その他の機能が日本語の会話内容をどの程度扱えるかはREADMEに記載なし。（出典: https://github.com/Kilbex/Herdway）

## 最短手順

- README記載の手順：
```sh
git clone https://github.com/Kilbex/Herdway.git
git clone https://github.com/Kilbex/MemoPier.git
git clone https://github.com/Kilbex/MCPTare.git
git clone https://github.com/Kilbex/QuotaPier.git

cd Herdway
python3 -B ../MemoPier/tools/prepare-build.py
xcodebuild -project Herdway.xcodeproj -scheme Herdway \
  -configuration Release -derivedDataPath build/DerivedData \
  CODE_SIGN_IDENTITY=- build
open build/DerivedData/Build/Products/Release/Herdway.app
```
引き継ぎを試す手順は、Sessionsで「Ended on a limit」のセッションを選び、Projects → Memory & notesでWork Notesを確認し、セッションから「Continue in Codex」を選択して提案プロンプトと残りの確認項目を見直し、CopyまたはOpen in Terminalを選ぶ流れです。Terminalを選ぶと同じフォルダーで新しいセッションを開始するとREADMEにあります。

## 変更履歴

- 2026-12-22: 初回登録
