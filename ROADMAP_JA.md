1. 今後の開発優先順位
順位	開発内容	対象
1	720p SKIP専用高速エンジン	H.264
2	GPU Lookahead・MB-tree・AQ	H.264
3	参照領域単位の先行公開	H.264
4	I/IDRフレームGPU化	H.264
5	Reference-centric Batch ME	H.264
6	GPU Pre-Binarization	H.264
7	動的DAG・GPUタスクスケジューラー	H.264
8	RDNA2・ISAレベル最適化	H.264
9	GPU-native符号化エンジン	H.264
10	上記技術のH.265への移植	H.265
11	GPU Deblocking・SAO・VRAM DPB	H.265
12	両コーデックの共通基盤最適化	共通

実際の着手順はOracleによって変更し、実装難易度ではなく削減可能時間を優先します。
2. H.264でこれから実装する技術
Phase 1：720p専用超高速エンジン
- P-SKIP/B-SKIP専用カーネル
- Zero-MV Pre-ME
- 全MB一括SKIP候補判定
- 非SKIP MBのみStream Compaction
- SKIP確定時のME・RDO・Transform省略
- 0-Wavefront P/B-ref再構成
- Inter Fast PathのVRAM DPB対応
- 静止領域の参照画像再利用
- 複数フレーム一括SKIP判定
- 低残差Trellis Quantization
- 低残差Chroma専用処理
- 低動き映像専用Persistent Kernel
- CPU AVX-512による事前分類
- 非SKIP領域のみGPU処理
- CPU/GPU適応ルーティング
- IPC完全バイパス
- Y4M入力の非同期読み込み
- 720p専用軽量DAG
Phase 2：GPU Lookahead・MB-tree・AQ
- Lookaheadの全面GPU化
- Low-resolution画像のGPU生成
- Lookahead MEのWave32協調処理
- SATDのGPU計算
- MB-tree伝播処理のGPU化
- AQ統計量のGPU生成
- Scene Cut検出
- B-adapt候補の並列評価
- Weighted Prediction解析
- QPオフセットのGPU生成
- Lookahead MVの本符号化MEへの再利用
- Lookahead結果のVRAM常駐
- Lookaheadと本符号化の非同期実行
- GOP全体の事前並列解析
- Rate Controlの事前計算
- 適応Lookahead深度
- I/IDRフレームの先行処理
現在の--rc-lookahead 8に依存せず、より深いLookaheadを使用しても高速な構造を目指します。
Phase 3：参照フレーム依存の抜本的削減
- 参照画像の行単位先行公開
- 参照画像のタイル単位先行公開
- Deblocking済み領域の逐次公開
- Half-pel生成済み領域の逐次公開
- ME探索範囲に応じた参照待機制御
- Pフレーム全体の完成待ち排除
- 複数Pフレームの同時進行
- B-ref参照階層のDAG化
- 参照フレーム優先スケジューリング
- 依存待ち中の別フレーム処理
- 複数GOPの同時実行
- 独立Closed GOP並列化
- 投機的MEと局所再評価
- GPU Ready Queue
- 静的Wavefrontから動的DAGへの移行
- Workgroup間Spin Waitの排除
Phase 4：GPU完結型エンコーダーの完成
- I/IDRフレームのGPU化
- 全フレームの直接ビットストリーム出力
- CPU再符号化の完全排除
- CPU Import処理の完全排除または簡素化
- VRAM DPBの適用範囲拡大
- GPU側参照フレームリスト管理
- GPU側Motion Field管理
- GPU側参照画像寿命管理
- GPU側Syntax Element生成
- GPU側Rate Control補助統計
- 非参照B専用カーネル
- P/B-ref専用カーネル
- Iフレーム専用カーネル
- CPUへの画素Readbackの原則廃止
Phase 5：Motion Estimation・Infinity Cache最適化
RX 6500 XTの16MB Infinity Cacheを最大限活用する設計にします。
- Reference-centric Batch ME
- 複数Bフレーム間の参照タイル共有
- 階層的Motion Estimation
- Lookahead MV再利用
- 時間方向Motion Field伝播
- Global Motionによる探索範囲削減
- 隣接MB間のME結果共有
- 16×16・8×8・4×4コストの再利用
- 複数MV候補のWave内並列評価
- 動き量に応じた探索範囲変更
- SAD/SATDの早期終了
- Half-pel補間結果の再利用
- Quarter-pel協調処理
- ME・MC・Transform・Quant融合
- Strip-Mining
- 参照画像のタイル配置
- 中間残差・係数のVGPR/LDS常駐
- グローバルメモリ書き戻し削減
- 必要領域のみSub-pel生成
- キャッシュ局所性を考慮した処理順序
Phase 6：PLDI・RDO・Transformの高度化
- PLDI Stage 1/2のさらなる分離
- Intra8×8 Dual-Wave RDO
- Intra4×4階層探索
- Intra16×16専用高速経路
- 真の隣接MPM候補評価
- 適応Top-1/2/3/4探索
- 原画像を利用した候補事前生成
- SAD→SATD→RDOの段階的探索
- Intra方向の勾配予測
- QP別探索候補数調整
- 参照階層別探索精度調整
- Intra採択MBのみStream Compaction
- Chroma U/V並列RDO
- 勝者の係数・再構成画像直接出力
- 重複Transform・Quant・IDCT排除
- 4×4/8×8整数変換の完全レジスタ化
- DC係数専用高速経路
- 疎な係数分布向けIDCT
- GPU Trellis Quantization
- 適応Residual Pruning
- Adaptive 4×4/8×8 Transform
現在のY-BD-rate +0.931%を改善し、さらなる探索削減に必要な画質マージンを確保します。
Phase 7：CABAC・CPU処理の徹底的削減
- GPU Pre-Binarization
- Significant Coefficient Flag事前生成
- Last Significant Flag事前生成
- CABAC Context Index補助情報生成
- Bypass Bin一括処理
- 複数独立CABACストリームのAVX-512処理
- フレーム間CABAC並列化
- スライス間CABAC並列化
- MB行単位のCABAC入力受け渡し
- GPU処理とCPU CABACの完全非同期化
- CABAC Contextテーブル最適化
- NAL生成のSIMD化
- エミュレーション防止処理のSIMD化
- GPU CABACの実験
- CPUスレッドAffinity最適化
- AVX2/AVX-512の動的選択
- AVX-512 VNNIの活用
- LTO・PGO
- GCC/Clang生成コード比較
- CPUロック競合・False Sharing排除
Phase 8：RDNA2の物理性能限界追求
- 全カーネルのISA逆アセンブル
- Zero-Scratch化
- VGPR Live Range短縮
- SGPRへのデータ移動
- LDS Bank Conflict排除
- 動的配列インデックス排除
- Wave32/Wave64の比較
- 8/16/32レーン処理単位の最適化
- 1 Wave当たり複数ブロック処理
- ds_bpermuteによるレーン間通信
- Subgroup Reduction最適化
- amd_sad4・amd_msadの活用
- Packed整数演算
- ベクトルLoad/Store
- Memory Coalescing
- 分岐発散削減
- コンパイル時カーネル特殊化
- カーネル自動生成
- VGPR/LDS/Workgroup自動探索
- LLVM/AMDGPUコード生成改善
- RDNA2手書きISAカーネル
Phase 9：CPU/GPU統合動的DAG
- GPU側動的タスクグラフ
- CPU/GPU統合Dataflow Engine
- GPU Ready Queue
- 動的WorkSlot管理
- 動的バッチサイズ
- 適応バッチ待ち時間
- 参照フレーム優先キュー
- Workgroup負荷均等化
- Atomic操作集約
- CPU/GPU動的Work Stealing
- 予測完了時刻による処理割り当て
- GPU混雑時のCPUルーティング
- OpenCL Command Buffer（対応時）
- Out-of-order Queue（対応時）
- clFinish()のホットパス排除
- カーネル融合・分割の自動最適化
- リアルタイム性能統計による自己調整
- CPU/GPU統合自動チューナー
Phase 10：GPU-native H.264への全面再設計
既存のx264構造が性能上限になった場合は、以下を実施します。
- x264符号化ループからの完全分離
- GPU主体の符号化制御
- 投機的符号化と局所Rollback
- 複数候補の並列再構成
- GPU主体のRate Control
- 統計モデルによるRDコスト推定
- 機械学習による候補探索削減
- Optical FlowによるMV候補生成
- GPU/CPU協調Trellis
- Vulkan Computeとの比較
- D3D12 Computeとの比較
- HIP/ROCmとの比較（対応環境に限る）
- 符号化エンジンの全面再構築

3. H.264で確立した後、H.265へ移植する技術
H.264の開発中から、以下の技術についてはH.265への移植可能性を意識します。ただし、H.264の性能を犠牲にする過剰な共通化は避けます。
技術	H.265への適用
VRAM常駐DPB	可能
ZERO_SNAP	可能
PIN_VRAM_REFS	可能
VRAM_PIPE	可能
GPU Deblocking	規格別実装
GPU SAO	H.265専用追加実装
GPU Lookahead	可能
GPU MB-tree	CU-treeとして実装
GPU AQ	可能
GPU Pre-Binarization	規格別実装
AVX-512 CABAC	規格別実装
参照領域先行公開	可能
動的DAG	可能
Reference-centric ME	可能
Strip-Mining	可能
Infinity Cache最適化	可能
Wave32協調ME	可能
Zero-Scratch	可能
PLDI	可能
Dual-Wave RDO	可能
適応Top-K探索	可能
Stream Compaction	可能
SKIP専用高速経路	64×64 CU等へ拡張
Trellis Quantization	RDOQとして実装
Compact Syntax転送	可能
非同期DMA	可能
GPUタスクスケジューラー	可能
自動チューニング	可能
GPU-native Engine	可能

4. 今後の性能目標
H.264 1080pの追加高速化目標
現在の正式達成倍率：8.49x次の目標倍率
15.0x

10x
20x
30x
40x




必要な追加高速化1.77倍

必要な時間短縮43.4%


同一CPU基準を使用した場合の逆算値。
目標倍率	現在から必要な時間短縮
10x	15.1%
12x	29.3%
15x	43.4%
20x	57.6%
25x	66.0%
30x	71.7%
40x	78.8%

5. 開発エージェントに入力する新しいゴール
最優先ゴール：H.264の物理性能限界までの高速化
Core i5-11400F（AVX-512）＋ RX 6500 XT（RDNA2/gfx1034/4GB）におけるH.264ハイブリッド動画エンコーダーの徹底的な高速化を最優先する。

現在のH.264 1080p正式8.49x達成版を起点とし、720p・1080pの双方で、画質・圧縮効率・規格準拠を維持しながら総処理時間を最小化する。

H.265単独の追加高速化は当面保留する。H.264で確立した技術を後からH.265へ移植する。

10x、15x、20x、30xなどの固定倍率を終了条件としてはならない。
最優先実装項目
1. H.264 720p向けSKIP主体の超軽量符号化エンジン。
2. GPU Lookahead・MB-tree・AQ・Lookahead MV再利用。
3. 参照画像の行・タイル単位先行公開。
4. P/B-refの参照依存チェーン短縮。
5. I/IDRフレームGPU化。
6. 全フレームの直接ビットストリーム出力経路拡張。
7. CPU再符号化・Import・画素Readbackの排除。
8. Reference-centric Batch ME。
9. Strip-Mining・Infinity Cache局所性最適化。
10. PLDI Dual-Wave RDO・適応Top-K・真のMPM候補評価。
11. GPU Trellis Quantization・Transform/Quant/Recon融合。
12. GPU Pre-Binarization・AVX-512並列CABAC。
13. CPU/GPU統合動的DAG・Ready Queue。
14. 動的WorkSlot・自動バッチ制御・適応負荷分散。
15. RDNA2専用ISA・Zero-Scratch・Packed整数演算。
16. GPUカーネル自動生成・統合自動チューニング。
17. 投機的符号化・局所Rollback。
18. GPU-native H.264エンコーダーへの全面再設計。
前掲410項目および最新310項目の高速化候補をすべて検討対象とし、既に実装済みのもの、部分実装、未実装、不採用を分類すること。
開発方針
実装難易度ではなく、理論的な削減可能時間と実測クリティカルパスへの影響が大きいものから着手する。

局所的なカーネル最適化に固執しない。必要に応じてx264内部構造からの完全分離、データ構造、参照管理、スケジューラー、符号化アルゴリズムの全面的な再設計を許容する。

CPU残存Oracle、GPU単独Oracle、転送Oracle、CABAC Oracle、Lookahead Oracle、依存関係Oracle、ISA解析、Roofline分析を継続的に実施し、現行構造の性能限界を特定する。

GPU化率ではなく総壁時間を最小化する。CPUの方が速い処理はCPUで実行してよい。
品質・検証条件
- 実ビットレート差±0.5%以内を基本とする。
- Y-PSNR差−0.10dB以内。
- SSIM差−0.0005以内。
- 6点BD-rate +1%以内。可能ならCPU単独を上回る。
- U/V-PSNR、VMAF、最低フレームPSNRを評価する。
- 全参照フレームの独立デコード画素一致。
- ffmpeg -xerror 0エラー。
- SHA-256による決定性確認。
- 正式Warm ABBAおよびCold Start計測。
- 複数映像による汎化性能検証。
- 公平に最適化したCPU単独基準との比較。
- OracleやCPUフォールバックを正式なGPU性能と混同しない。
H.265への展開
H.264の高速化を優先し、その後、GPU Lookahead、参照領域先行公開、GPU DPB、ZERO_SNAP、VRAM_PIPE、AVX-512 CABAC、Reference-centric ME、動的DAGなどをH.265へ移植する。

H.265固有のGPU SAO、CU-tree、RDOQ、64×64 SKIP/Merge高速経路については、H.265開発フェーズで追加実装する。

共通化できる機能は将来的な移植を考慮するが、共通化のためにH.264の実行性能を犠牲にしてはならない。
自律実行・進捗管理
通常の可逆的な実装変更、ビルド、実験、ベンチマークについて、逐一ユーザーの許可を求めない。

仮説立案、実装、計測、品質検証、採用または切り戻し、次のボトルネック分析を繰り返す。

各マイルストーンでRX6500XT_進捗レポート_2026-11-30.mdを更新する。実測値、変更ファイル、SHA-256、再現コマンド、採用・不採用理由、未解決課題、次の実施項目を記録する。

レート制限やコンテキスト上限に達しても、次のセッションから正確に再開できる状態を維持する。

固定倍率の達成を理由に終了せず、合理的な代替アーキテクチャまで検証し、現行ハードウェアにおける性能限界を説明できる段階まで開発を継続すること。