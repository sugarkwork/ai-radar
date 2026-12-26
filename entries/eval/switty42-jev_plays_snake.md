---
name: "Jev Plays Snake"
genre: "eval"
url: "https://github.com/switty42/Jev_Plays_Snake"
repo: "switty42/Jev_Plays_Snake"
license: "unknown"
stars: 2
language: "Python"
created: "2026-11-14"
updated: "2026-11-14"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 2458
archived: false
flags: ["unverified"]
risk_notes: "README記載のスコア、応答時間、APIエラー数、費用は作者報告で、独立した実測ではありません。記載されたUbuntu・Python・tmux環境やTypeSafe APIでの再現性、現在のAPI料金・利用条件は確認していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2123770926877552734"]
fetched_at: "2026-12-26T02:29:07.413846+00:00"
---

# Jev Plays Snake

## 出来ること

- ターミナル上のSnakeを、画面を読み取って矢印キーを押す外部ボットにプレイさせます。各手で盤面をテキスト化し、ルールと合法手をJevに渡して方向を選ばせます。比較用に、組み込みの経路探索プレイヤーも利用できます。

## 目的・背景

- READMEによると、ゲーム内部のコードやメモリに触れず、人が操作するように画面を読み、キー入力する方式でJevのリアルタイム判断を試すプロジェクトです。README記載の100ゲームでは平均スコア9.3、最高27、応答時間中央値125ms、20,518回の呼び出しで総費用1.10ドルと報告されています。これらは作者の報告値です。

## 依存関係

- Python 3の標準ライブラリとtmuxが必要です。Jevを使うにはTypeSafe APIキーをキー用ファイルまたは`TYPESAFE_API_KEY`環境変数で設定します。経路探索プレイヤーの実行にはAPI呼び出しは不要とREADMEにあります。

## 実行条件

- READMEではUbuntu、Python 3.14、tmux 3.6でテストしたと記載されています。端末は40×20の盤面全体が表示できるよう、最低90列×33行にします。実行時は`s​​nake.py`と`snake_bot.py`のあるディレクトリから起動します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3とtmuxを用意し、TypeSafe APIキーを`jev_key.txt`に置くか`TYPESAFE_API_KEY`に設定します。
2. `python3 snake_bot.py --games 1`でJevに1ゲームプレイさせます。
3. 比較用プレイヤーは`python3 snake_bot.py --player algorithm --games 1`で起動します。READMEでは1ゲームに数時間かかる場合があるとしています。

## 変更履歴

- 2026-12-26: 初回登録
