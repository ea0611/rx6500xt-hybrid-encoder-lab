# 設計資料

ユーザー指定の「OpenCL構成比較」チャットをread_threadで読み、現在の開発方針と照合しました。開発候補の採択はローカル実装と実測を根拠にしています。

- AMD RX 6500 XT仕様 https://www.amd.com/en/products/graphics/desktops/radeon/6000-series/amd-radeon-rx-6500-xt.html
- AMD GPUOpen occupancy解説 https://gpuopen.com/learn/occupancy-explained/
- OpenCLバッファ転送とイベントの仕様 https://registry.khronos.org/OpenCL/specs/unified/html/OpenCL_API.html
- x264 upstream https://code.videolan.org/videolan/x264
- AMD AMF SDK https://github.com/GPUOpen-LibrariesAndSDKs/AMF

RX 6500 XTの固定機能H.264/H.265エンコード機能は利用できません。この研究は汎用ComputeとCPUの協調実装です。非同期Submit/Query、Surface Pool、Backpressure、GPU常駐化の設計を参考にできます。D3D11VA/OpenCLの共有とデコード連携は、拡張対応確認と実装・性能検証が残る候補です。
