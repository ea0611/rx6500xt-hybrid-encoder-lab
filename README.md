# RX 6500 XT Hybrid Encoder Lab

Core i5-11400F（AVX-512）とRadeon RX 6500 XT（gfx1034）によるCompute主体のH.264/H.265ハイブリッドエンコーダー開発記録です。H.264の720p高速化を最優先に進めています。

## 2026-12-02の到達点

| 条件 | Warm ABBA | Cold | 画質・圧縮効率と制約 |
|---|---|---|---|
| H.264 1080p riverbed 250f、Wave 11凍結版 | **10.569倍、1.0799秒** | 6.925倍、1.6481秒 | レート100.049%、ΔY +0.0576 dB、ΔSSIM +0.000978。6点Y-BD-rate −0.4918% |
| H.264 1080p、直近の完了済みWave 12試験 | **10.4805倍、1.0897秒** | 生記録参照 | Y-BD-rate −0.4916%、SSIM −1.7427%。VMAF基準BD-rateは+10.4846% |
| H.264 720p vidyo1 300f | **1.4042倍、0.9465秒** | 0.8869倍、1.4987秒 | レート99.708%、ΔY −0.0173 dB、ΔSSIM +0.000277。U/V −0.458/−0.5063 dB |
| H.265 1080p riverbed 250f | **9.4326倍、3.6867秒** | 8.5524倍、4.0661秒 | レート99.944%、ΔY −0.0111 dB、ΔSSIM +0.000942 |
| H.265 720p | 過去記録で約1.04〜1.21倍 | 未確定 | 最新の厳密受入点の確定が残る |

倍率の分母は各試験で実測したCPU mediumです。素材やCPU温度、CPU実測値が異なる倍率を同一の比較として扱うことはできません。

## 読む順序

- [現状と未達項目](STATUS_JA.md)
- [全開発進捗レポート](DEVELOPMENT_HISTORY_JA.md)
- [新ロードマップ](ROADMAP_JA.md)
- [検証規約と記録の読み方](VALIDATION_JA.md)
- [再現・再開手順](REPRODUCE_JA.md)
- [直近セッション引継ぎ](SESSION_HANDOFF_JA.txt)

## ソースと生記録

- [ソース一式](sources-20261202.zip)と[ファイル別SHA-256](source_index.json)
- [実験結果・凍結版のソース断片・履歴](evidence-and-frozen-builds-20261202.zip)と[収録一覧](evidence_index.json)
- [公開ファイルのSHA-256](SHA256SUMS.txt)
- [凍結済みファイルの照合結果](manifest_audit.json)
- [H.264 Wave 11](h264_wave11_summary.json)、[直近Wave 12](h264_wave12_summary.json)、[H.264 720p](h264_720p_summary.json)、[H.265 1080p](h265_1080p_summary.json)

アーカイブにはソースの著作権表示、x264/x265のCOPYINGを収録しています。各ファイルの元のライセンス条件が適用されます。素材動画は利用者側で用意してください。

8倍・10倍等は中間成果です。720pの固定費とSKIP経路、GPU Lookahead・MB-tree・AQ、参照依存、I/IDR処理を実測の削減可能時間で優先し、現行ハードウェアの制約を説明できるところまで開発を継続する方針です。
