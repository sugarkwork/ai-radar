---
name: "Sculpting a 3D DeepSeek-chan with Only Blender Python Code—and Shipping It to the Web"
genre: "3d-motion"
url: "https://banipest.com/posts/deepseek-chan-3d/en/"
published: "2026-12-13"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2133464716756545848"]
fetched_at: "2026-12-25T06:20:51.575461+00:00"
---

# Sculpting a 3D DeepSeek-chan with Only Blender Python Code—and Shipping It to the Web

## テーマ

- BlenderのPython API（bpy）でDeepSeek-chanを手続き的に造形し、参照画像との比較で形状を修正する制作手法。正面・側面・背面のレンダーを参照画像と等倍で重ね、シルエットのIoUと輪郭のずれを確認する。顔は斜め方向の参照も追加し、鼻や目を個別に調整する。

## 著者の主張

- banipestは約10回の修正後、シルエットIoUが正面91.08%、側面93.77%、背面87.92%に達したと報告。顔には5方向の参照画像を用い、虹彩の大きさやまぶたの角度を調整したという。16ボーンのリグによる待機・歩行・走行と、Three.jsでの視線追従やモバイル操作も紹介している。

## 裏取り・注意点

- 記事本文で比較手順と作者の報告値を確認。IoUはシルエットの一致度であり、顔の立体形状全体の精度を保証しない。作者もカメラを回して顔の問題を発見したと記述している。公式READMEにはbpyスクリプト、16ボーンのリグ、Draco圧縮GLB、Three.jsビューアの説明がある。制作手順の実機再現とIoUの独立測定は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 制作記：https://banipest.com/posts/deepseek-chan-3d/en/
公式README：https://github.com/banipest/deepseek-chan-3d/blob/main/README.md
公式リポジトリ：https://github.com/banipest/deepseek-chan-3d
デモ：https://banipest.github.io/deepseek-chan-3d/

## 変更履歴

- 2026-12-25: 初回登録
