---
name: "Sleight-2B"
genre: "agent-framework"
url: "https://huggingface.co/xyrod6/Sleight-2B"
model: "xyrod6/Sleight-2B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "正答率や処理時間、タスク達成数はモデル作者の評価報告であり、独立した実測ではない。Windowsでは画面画像の評価は記載されているが、Windows PC上での一連の実行は未評価。対応言語は英語のみとモデルカードに記載。"
downloads: 1114
likes: 3
created: "2026-12-26"
updated: "2026-12-30"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/rS_alonewolf/status/2137968138654245005"]
fetched_at: "2026-12-31T11:09:21.928383+00:00"
---

# Sleight-2B

## 出来ること

- 画面の操作情報またはスクリーンショットと依頼を受け取り、クリック・文字入力・ショートカットなど次の操作を返す。確信が低い場合は、より大きなモデルを使うプランナーへ渡す構成をコード側で実装できる。モデル自体が画面を読み取って操作を実行するアプリではなく、画面取得と操作実行は利用側のコードが担う。

## 目的・背景

- 作者は、簡単なPC操作の判断を小型モデルに任せ、難しい操作だけをプランナーへ引き継ぐことで処理時間を短縮する用途を説明している。評価値は作者自身のテスト結果として提示されている。

## 収録ファイル

- モデルカードでは、MLX版、GGUF版、フルウェイトを案内している。サンプルコードの`hand.py`はMLX版とフルウェイトを扱い、GGUFは読み込まないと記載。スクリーンショット入力ではGGUF版に`mmproj`ファイルも必要。

## 実行条件

- Apple silicon搭載MacではMLX版と`mlx-vlm`、NVIDIA GPU搭載のWindowsまたはLinuxではフルウェイトと`torch`、`transformers`、`pillow`を使う例が示されている。Windowsでは操作情報の取得例として`pywinauto`も掲載。モデルカードは対応言語を英語のみとしており、Windows PCでの一連の実行は未評価と説明している。

対応言語: 英語のみ。（出典: https://huggingface.co/xyrod6/Sleight-2B）
日本語対応: 日本語対応の記載はなく、モデルカードは英語のみと明記している。（出典: https://huggingface.co/xyrod6/Sleight-2B）

## 使い方

- モデルと`hand.py`を用意し、画面上の操作対象一覧またはスクリーンショット、依頼文を`Hand.next`に渡す。返された操作を利用側コードで実行し、画面を再取得して繰り返す。`hand.run`では画面取得・操作実行・プランナーの各関数を渡す例がモデルカードにある。

## 変更履歴

- 2026-12-31: 初回登録
