---
name: "Customizing PyTorch Linux Wheels for Managed Software Stacks"
genre: "article"
url: "https://pytorch.org/blog/customizing-pytorch-linux-wheels-for-managed-software-stacks/"
published: "2026-12-21"
author: "Joshua Zhu, Zhuo Wang, Sanhong Li"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/OLDPANN/status/2136288709826019353"]
fetched_at: "2026-12-25T06:14:25.567217+00:00"
---

# Customizing PyTorch Linux Wheels for Managed Software Stacks

## テーマ

- PyTorch 2.16以降のLinux wheel修復ツールで、独立管理されたGPUランタイムを利用するための依存ライブラリ梱包設定を解説する。

## 著者の主張

- 記事ではMPIライブラリをwheelに同梱し、アクセラレータのランタイムは配備先で提供する例を示す。PYTORCH_RUNTIME_DEPENDENCY_POLICY=custom と PYTORCH_CUSTOM_WHEEL_DEPENDENCY_HOOK にPythonファイルのパスを設定し、copy_runtime_dependencies で展開済みtorchディレクトリを変更する。

## 裏取り・注意点

- 公式記事は、custom指定ではPython依存メタデータを変更しないと説明する。必要に応じてPYTORCH_EXTRA_INSTALL_REQUIREMENTSを別途設定する。プラットフォームタグの検証は構文のみで、ABI互換性やmanylinux準拠は保証しない。custom時のフック欠落はエラーになる。配布者はクリーンな配備環境で依存解決、GPU操作、タグの妥当性を確認する必要がある。公式wheelの既定方針は変わらない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- PyTorch公式ブログ、2026-12-21公開。著者はAlibaba CloudのProgramming Language and Compiler team所属と記載。https://pytorch.org/blog/customizing-pytorch-linux-wheels-for-managed-software-stacks/

## 変更履歴

- 2026-12-25: 初回登録
