---
name: "ComfyUIノード TelaBridge、動画の間をMiniMax H3で生成"
genre: "article"
url: "https://vfx-desk.com/articles/comfyui-telabridge"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2136331858002731184"]
fetched_at: "2026-12-25T11:18:07.207216+00:00"
---

# ComfyUIノード TelaBridge、動画の間をMiniMax H3で生成

## テーマ

- TelaBridgeを使い、MiniMax H3で動画の間を生成して接続するComfyUIの手順と設定。長い動画の指定区間の作り直しや、後続動画を使わない延長も扱う。

## 著者の主張

- 記事では、前後の動画から固定フレームを設定して間の映像を生成し、重複フレームを除いて動画を結合できると説明している。固定フレーム数の既定値は前後各5フレーム。著者の比較では、特定素材・設定・RTX 5060 Ti 16GB環境で、5フレーム固定は181.0秒、1フレーム固定は111.7秒、22フレーム固定は702秒だった。これは著者が記載した単一条件の結果で、一般的な性能を示すものではない。

## 裏取り・注意点

- 記事記載の手順ではTelaBridge Long Segmentで長い動画の区間を作り直し、TelaBridge Two Clipで2本の接続または延長を設定し、TelaBridge Concatで結合する。記事によれば、別途ComfyUI-Mie-Tela、Tela本体、MiniMax H3の重み、ffmpegとffprobeが必要。生成尺は「17の倍数＋5」フレームにそろう場合があり、指定秒数と出力尺が一致しないことがある。記事はREADME等を参照した手順と著者の比較を記載しているが、ノードの実機動作は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- VFX DESKの記事「TelaBridge 動画の間を補うComfyUIノード」。手順、依存条件、制約および著者による比較結果の出典。

## 変更履歴

- 2026-12-25: 初回登録
