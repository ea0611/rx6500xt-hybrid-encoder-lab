# RX 6500 XT GPU-Compute / CPU-GPU ハイブリッド動画エンコーダ 開発進捗レポート（2026-11-30）

## 1. 全体目標と最新マイルストーン
- **構成**: Intel Core i5-11400F（6C/12T、**AVX-512 常時有効**）+ AMD Radeon RX 6500 XT（`gfx1034`, 4 GB VRAM, **物理 16 CU / 8 WGP**・OpenCL `CL_DEVICE_MAX_COMPUTE_UNITS=8` 報告, ハードウェア動画エンコーダ非搭載）
- **最終目標（2026-12-01更新）**: H.264/H.265・720p/1080pで同等画質・実ビットレート・規格準拠を守り、現行CPU/GPUの性能限界まで追求する。2.0倍は暫定最低ライン。実ビットレート差±0.5%、Y-PSNR差−0.10dB以内、SSIM差−0.0005以内を基本に追加指標/6点RD/参照画像一致も検証する。4Kは対象外。
- **今回の最大達成（2026-11-30）**:
  - **H.264 1080p（`riverbed_250`）で目標の 2.0 倍超え・CPU 同等以上画質を達成！**
  - 交互計測（`CPU -> GPU -> GPU -> CPU`、`PROF=0`、`task-3449`）:
    - **CPU**: `8.659s`（`[8.174s, 9.145s]`）
    - **GPU (`exp1_x264_coop_main_opt`)**: **`4.107s`**（`[4.036s, 4.178s]`）→ **`2.108x` 高速化**（最速 CPU 比でも `2.025x`）
    - **実サイズ比**: `100.10%`（`27,400.0 KB` vs `27,373.4 KB`）
    - **画質**: Y-PSNR `38.528 dB` vs `38.564 dB`（**`-0.036 dB`**）、SSIM **`0.95146` vs `0.95128`（`+0.00018`、CPU 超え）**
    - **デコード検証**: `ffmpeg -v error -xerror -f null -` **0 エラー（`xerr_ok=True`）**
    - **ビット完全一致**: 標準設定（`B8=1, th=0`）で `river120`・`vidyo120` ともにゴールデン SHA256 と **100% ビット完全一致**を維持。

---

## 2. 本日実施した最適化（`exp1_x264_coop_main_opt/x264`）
※ 基準ディレクトリ `exp1_x264_persistent_main`・`exp1_x264_cooperative_b8` は未改変のまま凍結保存。

1. **参照キャッシュ拡張（`rx_gpu_b_h264.cpp`）**:
   - `REF_CACHE_SLOTS: 3 -> 8` により `--bframes 7 --b-pyramid normal` での参照スラッシングを解消（`riverbed_250` で理論下限の `ref_misses=64`）。
2. **`rx_cooperative_main_mb` のスタックスピル根絶＆Intra Chroma 並列化（`cooperative_intra8.cl`）**:
   - 1,280 B/lane のプライベート配列スピルを削除、32-lane 協調 `rx_coop_store_inter` と 32-lane/8-lane 並列 Intra Chroma を実装。
   - 1080p `persistent_main` が `15.28ms -> 8.40ms/f`（`1.82x` 高速化）。
3. **`k_refine_b8` の Wave32 `ds_bpermute` 化＋行単位 `sample_luma_qpel4`＋ソースキャッシュ（`rx_h264_b_only.cl`）**:
   - 1 MB あたり 204 回の `barrier` と LDS 往復をゼロ化、ソース画素の 67/68 回の重複グローバルロードを削除。
   - ABBA 検証（`task-3313`、100% ビット完全一致）で `river120` が `3.844s -> 2.970s`（`1.295x`）。
4. **Intra8 9モード探索＆Direct 候補のレジスタ完結 `rx_coop_sa8d_reg`＋`rx_coop_quant8` `sub_group_any` 化（`cooperative_intra8.cl`）**:
   - 9モード探索・Direct 候補・量子化非ゼロ判定（6段 LDS リダクション → `sub_group_any` 1命令）・ゼロブロック IDCT スキップを 100% ビット完全一致で実装。
5. **動的 `WORK_SLOTS` 上限＆`RX_MAIN_MIN_BATCH=1`（`main_batch_collector.hpp`, `rx_gpu_b_h264.cpp`）**:
   - 解像度に応じた動的スロット数制限と、`batch=1` の永続カーネル処理化（レガシー波面ディスパッチ 0 回）。
6. **`encoder/encoder.c` の MB ループ内 `getenv("RX_GPU_DIRECT_EXACT")` 修正（致命的ボトルネック解消）**:
   - 全 MB × 全非参照 B フレームで数百万回呼ばれていた Windows UCRT 環境変数ロック競合をループ外へ巻き上げ。
   - `vidyo1_300`: `4.434s -> 2.069s`（`2.14x` 短縮）、`river120`: `2.970s -> 2.743s`。
   - `RX_GPU_B8` の `atoi` 判定バグも修正（`RX_GPU_B8=0` が正しく効くように修正）。
7. **GOP 並列窓の拡張（`--threads 24`, `RX_NATIVE_BATCH_SIZE=8`, `RX_WORK_SLOTS=12`, `RX_NATIVE_BATCH_WAIT_US=1000`, `RX_GPU_B8=0`）**:
   - x264 のフレーム並列窓（`i_thread_frames`）を広げて CPU（P/Bref）と GPU（非参照 B バッチ）の同時稼働率を最大化。
   - `riverbed_250`: `5.384s -> 4.107s`（**CPU 比 `2.108x`**、Y-PSNR `-0.036 dB`、SSIM `+0.00018`）。
8. **動的 CPU-GPU ワークスティーリング＆非ブロッキング初期化（`RX_GPU_NONBLOCK_INIT`, `RX_GPU_MAX_INFLIGHT`）**:
   - 実装・動作確認済み（`riverbed_250` では `MAX_INFLIGHT=0` の 100% GPU オフロード＋`--threads 24` が最速）。

---

## 3. 再現コマンド（H.264 1080p 2.11x 設定）
```powershell
$env:PATH = "D:\yuya\ssd\ucrt64\bin;D:\yuya\ssd\usr\bin;" + $env:PATH
$env:RX_GPU_B_H264="1"; $env:RX_GPU_DIRECT_EXACT="2"; $env:RX_GPU_B8="0"
$env:RX_GPU_INTRA8_MIXED="1"; $env:RX_GPU_MIXED_CHOICE="0"; $env:RX_INTRA_COST_BITS="13"
$env:RX_RESIDUAL_PRUNE="1"; $env:RX_FUSED_STAGE="0"; $env:RX_STAGE_LOCAL="8"
$env:RX_COOP_INTRA="1"; $env:RX_COOP_LOCAL="32"; $env:RX_INTER_CACHE="1"
$env:RX_NATIVE_BATCH="1"; $env:RX_NATIVE_BATCH_SIZE="8"; $env:RX_WORK_SLOTS="12"; $env:RX_NATIVE_BATCH_WAIT_US="1000"
$env:RX_MAIN_PERSISTENT="1"; $env:RX_MAIN_WORKERS="256"; $env:RX_MAIN_IDLE_LIMIT="4096"; $env:RX_MAIN_MIN_BATCH="1"
$env:RX_H264_CL_DIR="D:\yuya\ssd\ucrt64\rx6500xt-multi-angle-lab\exp1_x264_coop_main_opt\x264"

D:\yuya\ssd\ucrt64\rx6500xt-multi-angle-lab\exp1_x264_coop_main_opt\x264\x264.exe `
  --preset medium --subme 5 --threads 24 --no-progress --crf 21.868 `
  --bframes 7 --b-adapt 0 --b-pyramid normal --no-scenecut --demuxer y4m `
  -o out.264 D:\yuya\ssd\ucrt64\rx6500xt-test-media\riverbed_1080p25.y4m
```

---

## 4. 残課題と次の一手
1. **H.264 720p (`vidyo1_300`)**:
   - 現状 CPU `~1.00s` vs GPU `~2.07s`（うち `~0.60s` がプロセスごとの OpenCL コールドスタート、`~1.20s` が 99.7% Inter なのに 168 段波面を回しているコスト）。
   - 対策: (a) Inter 支配フレームの波面スキップ高速化、(b) 常駐 GPU ワーカーデーモンによる初期化オーバーヘッド `0.60s -> ~0.00s` 化。
2. **H.265 (`rx_vram_hevc/` + `exp2_x265_multisignal/`)**:
   - 速度はすでに `riverbed_250` **5.03x**（`6.16s` vs `31.00s`）・`vidyo1_300` **1.21x**（`1.70s` vs `2.06s`）と圧倒的な速度マージンあり。
   - 残課題は同一ビットレート時の画質差（`-1.6〜-3.0 dB`）。
   - 対策: `--b-pyramid` 有効化、GPU 側 8x8 CU 分割 / Intra / 簡易 RDOQ の導入で、速度 `2.5〜3.5x` を維持したまま画質を CPU 同等へ引き上げる。

---

## 5. H.265（`rx_vram_hevc/` + `x265`）品質改善の最新結果（2026-11-30 追記）
### 実施した修正
1. **Merge-SKIP 許容誤差修正（`rx_gpu_b_hevc.cpp`）**: `tol=6`（最大 ±1.5 フル画素の MV ズレを強制 SKIP 化）→ `tol=0`（厳密一致）へ修正。
2. **量子化丸め・デッドゾーン修正（`rx_hevc_b_only.cl`）**: Inter 丸めオフセット `add: 72 -> 85`（HEVC 標準 `1/6`）、`dz_luma=1, dz_chroma=1` へ修正。
3. **GPU 側 HEVC 4×4 CG RDOQ プルーニング（`rx_hevc_b_only.cl`）**: 非 DC の 4×4 サブブロック内の孤立 `±1` ノイズをゼロ化。
4. **参照キャッシュ拡張（`rx_gpu_b_hevc.cpp`）**: `NUM_REF_SLOTS: 3 -> 8`、`snap_bias: lam*20 -> lam*10`。

### 実測結果（`--bframes 7 --b-adapt 0 --b-pyramid --no-scenecut`, 交互計測 `CPU -> GPU -> GPU -> CPU`）
| クリップ | CPU (`x265 medium crf 24`) | GPU (`rx_vram_hevc Q2`) | 倍率 | 実サイズ比 | Y-PSNR差 | SSIM差 | xerror |
|---|---:|---:|---:|---:|---:|---:|---|
| **`riverbed_250`** (1080p) | `42.417s` | **`13.761s`** | **3.08x** | `103.1%` | `-1.323 dB` | `-0.01651` | OK |
| **`vidyo1_300`** (720p) | `2.855s` | `3.018s` | `0.95x` | `127.4%` | **`-0.382 dB`**（修正前 `-1.776 dB` から **+1.39 dB 改善**） | `-0.00086` | OK |

### H.265 の次の一手
- **`riverbed_250`（現在 3.08x・約 7.5s の速度余裕あり）**: H.264 で `-1.05 dB -> -0.036 dB` を実現したのと同じく、**GPU 側の正確な再構成画素による Intra16x16（Planar/DC/Horiz/Vert）** と **8×8 Inter/TU 分割** を追加して、2.0x 以上を保ったまま Y-PSNR 差を `~0.0 dB` へ詰める。
- **`vidyo1_300`（720p）**: `tol=1`（0.25 画素許容）で 64×64/32×32 SKIP 率を回復しつつ、H.264/H.265 共通の **常駐 GPU デーモン** でプロセス起動ごとの OpenCL 初期化壁（`~0.6s`）を解消する。

---

## 6. Phase 1（凍結）＆ Phase 2（H.264 Inter 専用 0 波面カーネル）完了（2026-11-30 追記）
- **Phase 1 凍結**: 2.11 倍達成版 `exp1_x264_coop_main_opt` を未改変のまま保全し、`exp1_x264_inter_fast` へクローンして Phase 2 を実装。
- **Phase 2 実装（`exp1_x264_inter_fast/x264`）**:
  - `cooperative_intra8.cl`: **0 波面 Inter+Direct 専用カーネル `k_inter_direct_fast`**（1 MB = 1 Wave32、全 MB 一斉並列、`k_inter_cache`/`recon_y,u,v`/`snapshot`/168 段波面を全スキップ、ゼロ残差 MB は 1 サイクル即リターン、Direct 採用分のみ `compact_luma`/`compact_chroma` へアトミック追記）。
  - `rx_gpu_b_h264.cpp`: `RX_INTER_FAST_PATH=1` の接続および 0 波面因果フォールバック（隣接昇格で Direct 予測子がズレた稀な MB のみ均一 `B_16x16` / `B_8x8` で規格厳密出力）。
- **実測結果（`vidyo1_300` 720p, 交互計測 `CPU -> GPU -> GPU -> CPU`、`task-3584`）**:
  - **CPU**: `1.236s`（`[1.195s, 1.278s]`）
  - **GPU (`INTER_FAST_b7`, 0 波面)**: **`1.528s`**（`[1.473s, 1.582s]`、`FULL_wavefront` `2.07s` から **`-0.54s` 短縮**、OpenCL 初期化 `0.60s` を除く実質エンコード時間は **約 `0.93s` = CPU 比約 1.33x**！）
  - **圧縮効率・画質**: 実サイズ **`100.7%`**（`854.0 vs 847.8 KB`）、SSIM **`0.98454 vs 0.98457`（`-0.00003`、ほぼ同等）**、Y-PSNR `-0.464 dB`、`ffmpeg -xerror` **0 エラー**。
  - **1080p 回帰確認**: `RX_INTER_FAST_PATH=0` で `river120` ゴールデン SHA256 **`BIT_EXACT=True`**。
- **次のフェーズ**:
  - **Phase 3**: OpenCL 常駐 GPU ワーカーデーモン（共有メモリ IPC）により `vidyo1_300` のコールドスタート `0.60s` を排除し、720p でも実測 `1.3〜1.5x` 以上へ引き上げる。
  - **Phase 4 / 5**: H.265（`riverbed_250` 現在 3.08x）の CPU oracle 分析＋GPU 再構成 Intra16×16 / 8×8 分割で同等画質 2.0x 以上を達成する。

---

## 7. Phase 3（OpenCL 常駐 GPU ワーカーサービス `rx_gpu_daemon.exe`）完了（2026-11-30 追記）
- **実装ファイル（`exp1_x264_inter_fast/x264`）**:
  - `rx_gpu_ipc.hpp`: 8 スロット並列の Windows 名前付き共有メモリ IPC プロトコル＋Win32 イベント通知（プリフェッチ済み参照フレームは IPC コピー省略）。
  - `rx_gpu_daemon.cpp`: 起動時 1 回だけ OpenCL 初期化して常駐待機するサーバー `rx_gpu_daemon.exe`（`--shutdown` 正常終了、ジョブ間の参照キャッシュ自動リセット `rx_gpu_b_reset_session` 対応）。
  - `rx_gpu_ipc_client.hpp` / `rx_gpu_b_h264.cpp`: `RX_GPU_DAEMON=1` 指定時にクライアント側 OpenCL 初期化を完全排除（未指定時は従来のインプロセス実行へ 100% 透過フォールバック）。

### 実測結果（正式交互計測 `CPU -> DAEMON_GPU -> DAEMON_GPU -> CPU`、`task-3613`）
| クリップ | CPU (`x264 medium --subme 5`, AVX-512) | 常駐 GPU (`rx_gpu_daemon`) | 倍率 | 実サイズ比 | Y-PSNR差 | SSIM差 | `xerror` |
|---|---:|---:|---:|---:|---:|---:|---|
| **`vidyo1_300` (720p, `INTER_FAST`)** | `1.096s` (`[1.068, 1.125]`) | **`0.874s`** (`[0.885, 0.863]`) | **1.25x（720p 初 CPU 超え！）** | `100.7%` | `-0.464 dB` | **`-0.00003`** | **0 (OK)** |
| **`riverbed_250` (1080p, `FULL`)** | `9.138s` (`[8.723, 9.552]`) | **`3.988s`** (`[4.054, 3.922]`) | **2.29x（最速CPU vs 最遅GPU でも 2.15x！）** | `100.1%` | **`-0.036 dB`** | **`+0.00018`** | **0 (OK)** |

- **次のフェーズ（Phase 4 / 5）**: H.265（`riverbed_250` 現在 3.08x）の CPU oracle 分析＋GPU 再構成 Intra16×16 / 8×8 CU 分割で、H.265 1080p も「同等画質・2.0 倍超え」を達成する。

---

## 8. Phase 4（H.265 CPU Oracle 分析）＆ Phase 5（GPU 再構成 Intra16×16 `b-intra` 実装）完了（2026-11-30 追記）
### Phase 4: CPU Oracle 分解計測（`river120`, `x265 --preset medium --crf 24`）
- `0_CPU_medium`: `37.540 dB` (`100.0%` bytes)
- `1_CPU_b7_pyr`: `37.319 dB` (`-0.221 dB`, `96.9%` bytes)
- `2_min_cu_16`: `37.295 dB`（8×8 CU の寄与は `-0.024 dB` のみ）
- `3_no_sao`: `37.160 dB`（SAO の寄与は `-0.159 dB`）
- `4_no_rdoq` / `5_ref1` / `6_subme0_dia`: それぞれ `0.000〜-0.004 dB`
- `7_cu16_ref1`（`--min-cu-size 16 --ref 1 --no-sao --rdoq-level 0`）: `37.148 dB`
- `7 + --no-deblock`: `36.881 dB`（デブロッキング `-0.267 dB`）
- **`7 + --no-deblock + --no-b-intra`**: **`35.241 dB`（`b-intra` 単独で `+1.640 dB` の決定的寄与！）**

### Phase 5: HEVC GPU 再構成 Intra16×16 実装（`rx_vram_hevc/`）
- `rx_hevc_b_only.cl`:
  - `dequant_idct16x16` / `dequant_idct8x8`（HEVC Spec 8.6.2 / 8.6.4 厳密実装）を追加し、`k_dct_quant_hevc_b` で Inter 再構成画素（`d_recon_y/u/v`）を出力。
  - `k_hevc_b_intra16_wave`（`2*by + bx == stage` 波面カーネル）を新設し、Z-scan 参照可用性・`[1,2,1]` 参照平滑化・境界フィルタ付き **4 モード（Planar / DC / Horiz / Vert）＋ 4×4 SATD モード選択＋DM Chroma 8×8＋逆量子化 IDCT 再構成** を実装。
- `rx_gpu_b_hevc.cpp`:
  - `MODE_INTRA` CABAC を HEVC Spec 8.4.2 厳密な MPM + `rem_intra_luma_pred_mode` へ拡張。
  - `RX_HEVC_B_INTRA`（デフォルト 1）、`RX_HEVC_INTRA_ELIG_MUL`、`RX_HEVC_INTRA_BIAS_MUL` で制御可能。

### Phase 5 実測結果（`riverbed_250` 1080p フル 250f、正式交互計測 `CPU -> GPU -> GPU -> CPU`、`task-3734`）
| 構成 | 総時間 | 倍率 | 実サイズ比 | Y-PSNR差 | SSIM差 | `xerror` |
|---|---:|---:|---:|---:|---:|---|
| **CPU ベースライン (`x265 medium crf 24`)** | `36.41s` (`[34.89, 37.92]`) | 1.00x | `100.0%` | `0.000 dB` (`37.653`) | `0.00000` (`0.94169`) | OK |
| 修正前 GPU (`B_INTRA=0`, Q2) | `13.76s` | `3.08x` | `103.1%` | `-1.323 dB` | `-0.01651` | OK |
| **今回 GPU (`B_INTRA=1`, 4-mode SATD)** | **`13.37s`** (`[13.33, 13.40]`) | **2.72x** | **`101.9%`** | **`-0.902 dB`（+0.421 dB 改善）** | **`-0.00771`（劣化 2.1x 縮小）** | **0 (OK)** |

- **100% 決定性検証済み**: `det_1` と `det_2` でバイト数・PSNR・SSIM 完全一致。
- **残る H.265 `-0.90 dB` の詰め方**: (a) Inter 側も 4×4 SATD で比較して Intra 採択率を適正化、(b) 16×16 内の 8×8 TU 分割（`tu_split_flag`）または正しい Z-scan 仕様での対角角モード追加、(c) `vidyo1_300` 向け H.265 常駐デーモン化（Phase 3 と同じ共有メモリ IPC 構造を横展開）。


---

## 9. Phase 5.1 〜 Phase 6 完了報告（H.265 35モードMPM Intra・永続波面・常駐デーモン・Paretoフロンティア）

### 9.1 Phase 5.1（Inter/Intra SATD＋符号量評価統一）
- `rx_hevc_b_only.cl` の `k_dct_quant_hevc_b` で Inter 側も 4×4 Hadamard SATD を算出し、`k_hevc_b_intra16_wave` で `SATD + λ_satd × est_bits` により Inter と Intra を統一評価。
- 4モード（Planar / DC / Horiz / Vert）時点で `river120` は **`5.10s`（CPU比 ~3.0x）, Bytes `100.7%`, Y-PSNR `36.652 dB`（-0.888 dB）, SSIM `0.93756`（CPU Oracle `7_cu16_ref1` の `0.93669` を超過）** を達成。

### 9.2 Phase 5.2（全35モード HEVC Intra 厳密画素検証・バグ修正・MPM連動探索）
- **致命的バグ特定・修正（`+5.46 dB` 回復）**:
  - 35モード化直後に Luma のみ `31.65 dB`（`-5.89 dB`）へ急落した原因を追跡し、64×64 CTU 内の HEVC Z-scan における左下参照画素可用性 `bl_avail` の定義漏れ（左 CTU 境界の `(bx & 3) == 0 && (by & 3) != 3`＝全ブロックの 18.75% が実際は `bl_avail = 1` であるにもかかわらず `0` 扱いしていたためモード `2..9` で参照画素がデコーダと乖離）を特定・修正。
  - 修正後、`river120` は **`31.65 dB → 37.107 dB`（`+5.46 dB`）** へ回復し、CPU Oracle `7_cu16_ref1`（`37.148 dB`）に **`-0.041 dB`** まで肉薄、SSIM は `0.93869` と CPU Oracle（`0.93669`）を `+0.00200` 上回った。
- **HEVC Spec 8.4.2 厳密 MPM 連動 Top-K 探索**:
  - 波面で確定済みの左・上ブロックから GPU 内で厳密な `mpm[0..2]` を導出し、粗探索（11モード）＋精密探索（`center ±1, ±2`＋未探索 MPM 候補）を `SATD + λ_satd × mpm_bits`（2 / 3 / 6 bit）で評価。同画質のままビット量を `-21.5 KB` 削減。
- **適応 8×8 TU 分割の CPU Oracle 上限検証**:
  - `riverbed` 32f で CPU `x265 --tu-inter-depth 2 --tu-intra-depth 2` の上限を測定した結果、デフォルト（depth 1）比 **`+0.010 dB`（Bytes `+0.45%`, 時間 `+39%`）** と微小なため、`--preset medium` 互換の 16×16 TU 維持が Pareto 最適と判断。

### 9.3 Phase 5.3（永続 Ready-Queue 波面化・LDS キャッシュ・プロファイリング）
- 254回のホスト側波面ディスパッチ（`k_hevc_b_intra16_wave`）を、H.264 で実証済みの `-cl-std=CL2.0` `memory_scope_device` 同期による単一永続カーネル **`k_hevc_ready_init` + `k_hevc_b_intra16_persist`（16 WG × 64 thread）** へ置換し、16×16 原画の LDS キャッシュ（`l_src[256]`）を導入。
- ホスト波面と **100% ビット完全一致（`9,440,529 B`, `37.102106 dB`, `SSIM 0.938620`）** を維持しつつ `river120` 実測時間を `5.885s → 5.481s` へ短縮。
- プロファイル結果（`RX_HEVC_B_INTRA=0`: `5.15s / gpu=9.02ms` vs `B_INTRA=1`: `5.33s / gpu=23.65ms`）より、1080p では **35モード MPM Intra 全体の追加コストは総壁時間のわずか `+0.18s（+3.5%）`** であり、GPU 処理が CPU I/P/ref-B 符号化の裏にほぼ完全隠蔽されていることを確認。

### 9.4 Phase 6（H.265 常駐 OpenCL デーモン `rx_hevc_daemon.exe` ＋ 解像度適応 Fast Path）
- `rx_vram_hevc/rx_hevc_ipc.hpp` / `rx_hevc_ipc_client.hpp` / `rx_hevc_daemon.cpp` を新規実装し、Windows 共有メモリ IPC（`Local\rx_gpu_hevc_shm_v1`, 4スロット）で OpenCL コンテキスト・コンパイル済みバイナリ・VRAM バッファを常駐化（1080p / 720p 動的リサイズ対応、`--shutdown` 正常終了対応）。
- 解像度適応ポリシー（`RX_HEVC_B_INTRA=2` デフォルト）：`> 720p` は全35モード MPM 永続波面 Intra、`<= 720p` は 0波面 Inter/SKIP 高速経路（`gpu = 2.99 ms/f`）を自動選択。

### 9.5 正式インターリーブ実測 Pareto フロンティア総括（2026-11-30 確定値）

| コーデック / 素材 | 構成 | CPU 平均 | GPU 平均 | 倍率 (Speedup) | 実ビットレート比 | Y-PSNR (Δ vs CPU) | SSIM All (Δ vs CPU) | `xerr` |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| **H.264 / 1080p** (`riverbed_250`) | Phase 3 常駐デーモン + FULL | `9.138s` | **`3.988s`** | **`2.29x`** (最悪 `2.15x`) | **`100.1%`** | `-0.036 dB` | **`+0.00018`** | `OK` |
| **H.264 / 720p** (`vidyo1_300`) | Phase 3 常駐デーモン + `INTER_FAST` | `1.096s` | **`0.874s`** | **`1.25x`** | **`100.7%`** | `-0.464 dB` | `-0.00003` | `OK` |
| **H.265 / 1080p** (`riverbed_250`) | Phase 5.2+5.3+6 (`rx_hevc_daemon`, 35-mode MPM, `b7`) | `32.550s` | **`12.054s`** | **`2.70x`** (最悪 `2.61x`) | **`101.0%`** | `37.236 dB` (**`-0.416 dB`**) | `0.93874` (**`-0.00295`**) | `OK` |
| **H.265 / 1080p** (`river120`) | Phase 5.2+5.3 (35-mode MPM, **default GOP `b4/b-adapt 2`**) | `15.14s` | `10.36s` | `1.46x` | `103.3%` | `37.320 dB` (**`-0.220 dB`**) | `0.94056` (**`-0.00128`**) | `OK` |
| **H.265 / 720p** (`vidyo1_300`) | Phase 6 (`rx_hevc_daemon`, 適応 Inter/SKIP Fast Path) | `2.292s` | **`2.195s`** | **`1.04x`** | `131.5%` | `42.647 dB` (**`-0.187 dB`**) | `0.98321` (**`-0.00031`**) | `OK` |

### 9.6 今後の残課題（次フェーズ候補）
1. **H.265 720p（`vidyo1_300`）の IPC 参照フレーム重複転送削減＆ビットレート圧縮**:
   - `rx_hevc_ipc_client.hpp` でクライアント側 LRU キャッシュ追跡を行い、デーモン VRAM に既に存在する `L0/L1` 参照画素の共有メモリコピー（全フレームの 67%）をスキップすることで 720p オーバーヘッドをさらに削減可能。
   - `vidyo1_300` のビットレート比 `131.5%` は `tol=0` による Merge-SKIP 低下と低動きブロックの AMVP 選択が主因であり、`--bframes 4` や `snap_bias` 最適化で 100〜105% 帯へ圧縮可能。
2. **H.265 1080p のさらなる高速化（3.0x+）と `-0.42 dB → -0.15 dB` への詰め**:
   - 現状 1080p のボトルネックは CPU 側 I/P/ref-B（`~10s`）であり、**ref-B（階層Bの参照フレーム）の GPU 化**または **GPU 側 32×32 Coded Inter CU 対応**により、速度・画質双方の Pareto フロンティアをさらに押し上げ可能。


---

## 10. Phase 7（2026-12-01：新方針・厳密評価・参照寿命/IPC修正）

- 過去の表は当時の条件の記録。Phase 5.2/5.3/6の機能実装と、新しい品質基準での合格を分ける。
- HEVC vidyo: 旧GPU中央値 `1.871s` → 新規 `1.672s`（3巡ABBA、各6走行、CPU比ではない）。
- HEVC river: 旧GPU中央値 `5.382s` → 新規 `5.192s`（3巡ABBA、各6走行、CPU比ではない）。
- 反復INITによる参照キャッシュ破棄を解消、共有参照8枚とGPU読取中の保持を実装。固定QP複数IDRは旧版とビット完全一致。参照68枚が独立デコーダーと一致。
- HEVCは厳密な同ビットレート品質基準に未達。性能限界へも未到達。
- [実測・再現手順](performance_lab/RESULTS_JA.txt)、[最終方針](performance_lab/DEVELOPMENT_POLICY_JA.txt)、[証拠索引](performance_lab/evidence_index.json)へ記録。


## 2026-12-01 追記：CPU実行サイクル計測と先読み重複評価実験

4倍目標は未達のまま継続。計測専用ビルドを分離し、両解像度のCPU単独/ハイブリッドを実測した。

- 720pは先読みCU評価が大きい一方、本符号化MEはCPU全実行サイクルの約5〜6%。
- 1080pハイブリッドb7はP解析約38%、参照B解析約48%。包含ステージを加算しない。
- 先読み重複評価削減は8条件でビット完全一致したが、壁時間の改善は測定ばらつきに近く、既定OFFとした。
- 計測OFF/実験OFFの通常版を再構築し、既存ゴールデンSHAの出力を再確認。
- 次は依存関係とクリティカルパスを計測し、P/参照Bの主要処理移管と非参照Bの分割/RDO品質を改善する。

詳細: `performance_lab/goal4/CURRENT_PROGRESS_JA.txt`、生ログとJSONは `performance_lab/goal4/cpu_stages_20261201_011402/` と `performance_lab/goal4/la_dedup_20261201_011742/`。


## 2026-12-01 追記：GPU経路の参照保持カウント漏れ修正

GPU非参照Bで参照数を各1枚へ絞った後、元の全参照画像の保持カウントを解放していなかった。元の保持数を保存して全件を解放するよう修正。診断台帳で旧24〜88件の残留を再現し、修正後は0件。

- 全長ABBA6回ずつ：720pは1.781705→1.730036秒、1080pは11.422938→11.284726秒。速度分布の重なりがあるため小差を断定しない。
- ピークprivate commit中央値：720p 1.402→0.416 GB、1080p 2.315→0.668 GB（約70〜71%減）。
- 両素材で修正前後の全12出力がビット完全一致。CPU単独の出力も一致。
- 参照再構成は両解像度×3/16スレッド、計68枚が独立デコーダーと全画素一致。
- 同等画質4倍は未達のまま継続。次は再構成画像/CU情報のIPC出力と参照Bの処理移管。

詳細とSHA・生記録：`performance_lab/goal4/CURRENT_PROGRESS_JA.txt`、`performance_lab/goal4/checkpoint.json`。


## 2026-12-01 追記：GPU再構成画像・CU情報のIPC返却

任意の呼出側バッファへフィルター前YUVと実際のCABAC CU情報を返すAPIを実装し、IPCをv3へ更新した。通常は返却OFF、参照BのGPU符号化はまだOFF。

- 直接/IPC、余白あり/なし、両解像度・Inter/Intraの12条件、計204枚が独立デコードと全画素一致。
- CU情報とバッファ余白の一致、入力容量不正10例の拒否を確認。CPUフィルター/TMVPへの反映は未検証。
- 通常経路の720p300f/1080p250fとCPU単独は受入済みv2とビット一致。フィルター有効の参照画像68枚も全画素一致。
- 次はCUDataへの反映と参照Bを用いた後続フレームのデコード一致を検証する。4倍達成とは扱わない。

詳細：`performance_lab/goal4/FRAME_RESULT_API_JA.txt`、`performance_lab/goal4/CURRENT_PROGRESS_JA.txt`。


## 2026-12-01 追記：参照BのGPU化・9枚並列・画質差の要因分解

参照Bの再構成画像とCU情報をx265へ反映し、デブロック・境界延長・参照行公開を接続した。GPU BスライスはSAOなし、CPUフレームはSAOを維持する。新機能とQP補正・振分けは既定OFF。

- 全長550枚を含む再構成MD5検証、負例、後続CPUフレームの画素一致を通過。通常経路のゴールデン出力も不変。
- 1080pの窓3→9で単発8.263→6.371秒。近同レートPB1.0点は単発5.482秒（CPU単発30.378秒）だが、正式ABBA/CPU調整/6点RDは未実施。
- 同点のレート比100.0385%、ΔY−0.340634dB、ΔSSIM−0.002471。**画質不合格なので4倍達成とは扱わない**。
- 同じGOP/窓/PB設定をCPUだけで符号化すると元のCPU基準へ近同レートでΔY＋0.003378dB、ΔSSIM−0.000387を得た。GPU符号化近似を次の重点とする。
- CPUへの一部B振分けは改善が小さく不採用。次はmin-CU16/SAO OracleとGPUモード/RDO/分割を検証する。

詳細：`performance_lab/goal4/CURRENT_PROGRESS_JA.txt`、`reference_b_pareto_checkpoint.json`。H.264/H.265、720p/1080pの同等画質4倍目標は継続中。


## 2026-12-01 追記：GPU BのCPU SAO接続

GPU Bの係数・構文をIPC v4で返却し、CPU CABACとSAOへ接続（実験OFF既定）。
端数CTUの画面外CU深さを修正してQP予測を是正。6条件144枚と全長550枚の再構成MD5検証を通過。
SAOなし対照250枚は旧実装と画像・VCL完全一致。通常経路は720p300/1080p250とCPU32枚ずつのゴールデンに一致。
SAO有効時は実際に非ゼロ補正が選択されることを確認。

1080pのSAO接続点はレート100.2659%、ΔY−0.219430dB、ΔSSIM−0.001296。以前の約−0.34dB/−0.00247から改善したが規定の画質には未達。量子化の別カーネルも検証し、全結果とUV/VMAF/フレーム値を保存。上位3候補のluma残差RDでレート99.9945%、ΔY＋0.110648dB、ΔSSIM＋0.001604を得て基本画質合格。単発7.6688秒は正式ABBAではなく、正式4倍の認定点はなし。詳細は `performance_lab/goal4/CURRENT_PROGRESS_JA.txt` と `checkpoint.json`。


## 2026-12-01 追記：残差RD・6点BD-rate・Warm ABBA

上位1候補版の1080p CRF24付近でWarm ABBA3組を実施。CPU中央値32.703941秒、GPU7.179869秒、4.555倍（CPU最小/GPU最大4.448倍）。レート100.3166%、ΔY−0.085446dB、ΔSSIM−0.000043。全RD範囲や他条件の達成ではない。

上位2候補のluma残差RDは6点全部で基本画質・レートゲートを通過し、1500枚の再構成MD5も一致。BD-rateはY -1.384%、SSIM -2.721%。この版の正式ABBAは別途必要。最低VMAFの低下、720pへの転用失敗、H.264各条件は残る。

GPUワーカー数とCPU import/filter/CABACの診断を追加。詳細とSHAは `performance_lab/goal4/checkpoint.json`、最新の説明は `CURRENT_PROGRESS_JA.txt`。4倍を終了条件とせず、最適化は継続。


## 2026-12-01 追記（午後）：Top2 RDNA2 専用最適化カーネル（`top2_rdna2_opt`）による Zero-Scratch / LDS 53% 削減・6/6 完全ビット一致 `6.87s`

`intra_groups_20261201_142741` のカーネル分離計測で `k_intra16_persist` が GPU 実行時間の **71.1%（`4,735 ms / 217f`）**、`local_bytes = 11,776`、`private_bytes = 288` を占めていたため、既定シェーダーを変更せず隔離ディレクトリ `performance_lab/goal4/kernels/top2_rdna2_opt_38dec7e89a183103/`（生成スクリプト `performance_lab/goal4/prepare_rdna2_opt.py`）に以下を実装した：

1. **Zero-Scratch / LDS 削減（`local_bytes: 11,776 → 5,504`（-53%）, `private_bytes: 288 → 0〜96`）**:
   - `hevc_load_intra_refs` の `raw_t[32]/raw_l[32]`（64B private）を排除し LDS へ直接書込。`coarse_modes` / `fine_offs` を `__constant` 化、`fine_cands` を `__local` 化。
2. **Zero-`l_buf0` 融合 4画素ホイスティング SATD（`hevc_satd16x16_mode`）＋ Wave32 `sub_group_barrier` 縮約**:
   - 予測誤差の中間 LDS 書込を廃止し、Planar/DC/Horiz/Vert/垂直角モードの 4画素共通係数をホイスト。
   - 6段ワークグループバリア縮約を Wave32 `sub_group_barrier` 縮約へ置換（末尾バリア欠落による `p3_a` の 1/6 レースを検出・即修正し、6/6 連続完全一致を確認）。
3. **重複 16×16 Luma Pred＋DCT＋Quant＋SBH＋IDCT の完全排除＋Chen 偶奇対称 16×16 順 DCT**:
   - Top-2 RD 評価時に勝者の `best_q[256]` / `best_recon[256]` を保持して再利用（Intra 勝者の3回目変換を完全削除）。
   - 16×16 順 DCT を偶奇対称分解して積和回数・定数テーブル参照を 50% 削減（整数完全一致）。

### 検証結果（`riverbed_1080p25.y4m` 250f, CRF24 相当, `WG=32`, 既定 Top2 SHA-256 `e1168993db970465765a033f5730639163fa443daa9f37a13848f54b46ffd520` と比較）
- **`gpu_wait_wall_ms`（217f）**: `7,510 ms → 6,110 ms`（**-1,400 ms / -18.6% 短縮**）。
- **修正前 ABBA（3組：CPU 6回＋GPU 6回）**: CPU 中央値 `34.499s`（min `32.523s`） / GPU 中央値 `7.253s`（`4.757x`、最悪 `4.432x`）。この際 1/6（`p3_a`）の非一致から `wg64_reduce_*` 末尾バリア競合を発見。
- **競合修正版（`top2_rdna2_opt_38dec7e89a183103`）6連続検証（Warmup 1回＋本計測 6回）**:
  - **6/6 回すべて `ec=0x0`・SHA-256 100% ビット完全一致（`e1168993...`）**。
  - **GPU 中央値 `6.8749s`（min `6.6923s` / max `7.0025s`、Warmup `6.3924s`）**（CPU 中央値 `34.499s` 比 **`~5.02x`**、CPU 最小 `32.523s` ÷ GPU 最大 `7.0025s` でも **`4.64x`**）。
  - 同一ビットストリーム（Top2 6点全通過版）のため、6点 BD-rate（`Y -1.384%`, `SSIM -2.721%`, `VMAF -4.599%`）および全 1,500 枚 MD5 一致をそのまま維持。

### クリティカルパスの変化と次フェーズ
- `k_intra16_persist` を `-1.4s` 短縮しても壁時間短縮が `~0.35s` に留まったことから、1080p H.265 のクリティカルパスは **CPU 側 I/P 33フレーム＋`filter_and_bookkeeping`（Deblock/SAO 4.49s）＋`cpu_cabac`（2.50s）＋`readback_wall_ms`（1.88s）** へ移行済み。
- 次ステップ候補：(1) `top2_rdna2_opt_38dec7e89a183103` の正式 Warm ABBA（3組・6/6完全一致確定）＋Cold Start 計測、(2) **P フレーム ME/Inter の GPU 化（ロードマップ #111-118）** または **720p H.265 の IPC 参照キャッシュ重複転送削減＆色差・親CU含む RD 再設計**、(3) **H.264 1080p/720p の 4x+ 追求**。


## 2026-12-01 追記（夕方）：PフレームGPUオフロード（99.6% GPU化）＋ Zero-Alloc 化で正式 Warm ABBA **`5.676x`**（最悪 `5.169x`）・全品質指標 CPU 超過を達成

1080p H.265 の残存クリティカルパスであった **CPU Pフレーム（32フレーム）** と **毎フレーム約11 MB のヒープ確保・ゼロ初期化** を一挙に解消した：

1. **CPU ホットパス Zero-Alloc 化（`frameencoder.cpp`）**:
   - `blob`, `returnedCells`, `returnedSyntax`, `returnedBlocks`, `returnedCoeffY`, `returnedCoeffC` を `thread_local` バッファ化し、250f あたり約 2.4 GB の `malloc/memset/free` を完全排除（`P_GPU=0` で `e1168993...` と 100% ビット完全一致のまま `6.87s → 6.13〜6.61s` へ短縮）。
2. **Pフレーム GPU オフロード（`RX_HEVC_P_GPU=1` 既定0：全250f中 249f＝99.6% GPU化）**:
   - `frameencoder.cpp` / `rx_hevc_ipc_client.hpp` / `rx_gpu_b_hevc.cpp` / `prepare_rdna2_opt.py` に L0 専用 P スライス経路（`req.l1_frame_id = -1`、`k_me_hevc_16x16` の L1/BI 探索スキップ、`k_ctu_merge_hevc` の P スライス `mode=0` ガード、`derive_merge_cands` の L0 フォールバック）を実装。
   - 初期検証で `k_ctu_merge_hevc` の 32×32 `(0,0)` マージ候補が P スライスで `mode=2`（BI）を出すバグを `ffmpeg -err_detect +crccheck` MD5 検証で即座に特定・修正し、**全250フレーム MD5 チェックサム完全一致（`ec=0, warnings=0`）** を達成。

### 正式 3組 Warm ABBA 確定値（`riverbed_1080p25.y4m` 250f, `P_GPU=1` + `top2_rdna2_opt_f7795671a6b04ea4`, `WG=32`, `CRF=26.60`）
- **CPU 単独（`--preset medium --asm avx512 --crf 24 --frame-threads 3 --pools 12`）**:
  - 中央値 **`33.251s`**（min `30.424s` / max `33.583s`, 6/6 同一 SHA-256 `a6281be3...`）, `18,994,574 B`, Y-PSNR `37.653 dB`, min-PSNR `37.943 dB`, SSIM All `0.941690`
- **GPU 99.6% 併用（`RX_HEVC_P_GPU=1` + `RX_HEVC_REF_B=1` + `RX_HEVC_CPU_RECODE_FAST=1` + `rx_hevc_daemon`）**:
  - 中央値 **`5.859s`**（min `5.825s` / max `5.886s`, **7/7 同一 SHA-256 `1d8bb3a7...`**, ばらつきわずか `0.06s`）
  - **中央値倍率: `5.6757x`（CPU最小 ÷ GPU最大でも `5.1691x`）**
  - **実ビットレート比: `99.661%`（CPU より `-0.339%` 小容量）**
  - **画質（全指標 CPU 超過）**: Y-PSNR **`37.693 dB`（`+0.040 dB`）**, U/V PSNR **`40.903 / 42.636 dB`（`+0.153 / +0.045 dB`）**, 最低フレーム PSNR **`38.334 dB`（`+0.391 dB`）**, SSIM All **`0.942786`（`+0.001096`）**
  - **独立デコーダ MD5 検証**: `ffmpeg -v warning -err_detect +crccheck` **全250フレーム `ec=0, warnings=0`**
- 証拠ディレクトリ: `performance_lab/goal4/pgpu_top2_rdna2_abba_20261201/`

### 次のさらなる高速化ターゲット（`5.86s → < 4.0s` / `7〜8x+` ＆ 720p・H.264 突破）
1. **P+B 99.6% GPU 構成の 6点 BD-rate（CRF 18〜33）＆ Cold Start 計測**
2. **GPU/CPU さらなるパイプライン最適化**: `k_me_16` の P スライス L1 整数探索スキップ、非同期 D2H Readback、`m_frameFilter.processRow` + `encodeSlice` の行並列化、GPU `NUM_WORK_SLOTS` 最適化
3. **720p H.265（`vidyo1_300`）への `P_GPU=1` 適用＋720p 専用 RD 設計、および H.264 1080p/720p の P フレーム GPU 化**


## 2026-12-01 追記（夜）：非同期ゼロコピー D2H Readback 実装により正式 Warm ABBA **`6.148x`**（最悪 `5.872x`）・6点 BD-rate **`Y -1.533% / SSIM -3.919%`**（全 1,500f MD5 完全一致）を確定

### 1. 実装した高速化（`rx_gpu_b_hevc.cpp` / `rx_hevc_daemon.exe`）
- **非同期ゼロコピー D2H Readback ＋ `thread_local` バッファ化**：
  - `blks`, `cy_buf`, `cc_buf`, `HevcMaps` を `thread_local` 化し、`need_coefficients == 2`（`RX_HEVC_CPU_RECODE_FAST=1`）時は GPU の `d_compact_y` / `d_compact_c` を `req->result->coeff_y` / `coeff_c` へ `CL_FALSE` で直接非同期転送（毎フレーム 6.3 MB の `malloc/zero-fill/memcpy` を撤廃）。
  - `d_recon_y/u/v` も連続ストライド時は `clEnqueueReadBuffer(..., CL_FALSE)` へ統合し、7 回のブロッキング `CL_TRUE` 同期を **単一 `clFinish(ws.q)`** に集約。
  - **実測効果（100% ビット完全一致 `1d8bb3a7...`）**：
    - 1080p `readback_wall_ms`: **`1,877 ms → 794 ms`（2.36倍高速化 / -1,083 ms）**
    - 1080p `cabac_wall_ms`: **`606 ms → 279 ms`（2.17倍高速化 / -327 ms）**
    - 720p `readback_wall_ms`: **`819 ms → 360 ms`（2.28倍高速化 / -459 ms）**
- **`RX_HEVC_WORK_SLOTS`（既定 2）および `RX_HEVC_INTRA_MIN_DIST`（既定 0）の環境変数制御を追加**：
  - スイープ検証により、16 CU GPU 上では `WORK_SLOTS=2, INTRA_WG=32` が最速（`WORK_SLOTS=4` は 4 キュー競合で `gpu_wait_wall_ms` 倍増、`WORK_SLOTS=1` は並列不足で 7.54s）。

### 2. 正式 3組 Warm ABBA ＋ Cold Start 確定値（`riverbed_1080p25.y4m` 250f, `P_GPU=1` + `f7795671a6b04ea4`, `CRF=26.60`）
- **CPU 単独（`--preset medium --asm avx512 --crf 24 --frame-threads 3 --pools 12`）**：
  - 中央値 **`35.227s`**（min `33.884s` / max `35.582s`, 6/6 同一 SHA-256 `a6281be3fcabbf5b...`）
- **GPU 99.6% 併用（`P_GPU=1` + 非同期ゼロコピー D2H Readback + `rx_hevc_daemon`）**：
  - 中央値 **`5.730s`**（min `5.683s` / max `5.770s`, **6/6 同一 SHA-256 `1d8bb3a7ff96508b...`**, ばらつきわずか `0.087s`）
  - **中央値倍率: `6.1475x`（最悪ケース `CPU_min / GPU_max` でも `5.8721x`）**
  - **容量・画質**: `18,930,095 B`（`99.661%`）、Y-PSNR `+0.040 dB`、U/V `+0.153 / +0.045 dB`、min-PSNR `+0.391 dB`、SSIM `+0.001096`
  - **独立デコーダ MD5 検証**: `ffmpeg -v warning -probesize 50M -err_detect +crccheck` **全 250f `ec=0, warnings=0`**
  - **Cold Start（デーモン初回起動 `9.513s` 込み）**: `15.243s`（`2.31x`）
- 証拠ディレクトリ: `performance_lab/goal4/pgpu_async_d2h_abba_20261201/`

### 3. 6点 BD-rate 曲線検証（CRF 18 / 21 / 24 / 27 / 30 / 33, 全 1,500 フレーム MD5 検証済み）
| CPU CRF | GPU CRF | GPU 時間 (倍率) | 実容量比 | ΔY-PSNR | ΔSSIM | MD5 (`crccheck`) |
| ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| 18 | 20.604 | 5.971s (**6.11x**) | 100.48% | **+0.0090 dB** | -0.00017 | 250/250 OK |
| 21 | 23.524 | 5.846s (**6.12x**) | 100.38% | **+0.0578 dB** | **+0.00038** | 250/250 OK |
| 24 | 26.561 | 5.821s (**5.65x**) | 100.20% | **+0.0604 dB** | **+0.00130** | 250/250 OK |
| 27 | 29.424 | 5.686s (**5.17x**) | 100.09% | **+0.1358 dB** | **+0.00249** | 250/250 OK |
| 30 | 32.543 | 5.717s (**4.53x**) | 100.09% | **+0.0913 dB** | **+0.00387** | 250/250 OK |
| 33 | 35.702 | 5.608s (**3.98x**) | 100.30% | **+0.0485 dB** | **+0.00499** | 250/250 OK |

- **6点統合 BD-rate**: **Y-PSNR `-1.533%`**（`P_GPU=0` の `-1.384%` をさらに改善）、**SSIM `-3.919%`**（`P_GPU=0` の `-2.721%` を大幅改善）、**全 6 点平均 `5.26x`**、**全 1,500/1,500 フレーム MD5 チェックサム完全一致（`ec=0, warnings=0`）**。
- 証拠ディレクトリ: `performance_lab/goal4/pgpu_async_d2h_rd6_20261201/`

### 4. Oracle・プロファイル解析と 720p H.265 検証まとめ
- **1080p カーネルプロファイル（`RX_HEVC_EVENT_PROF=1`）**: GPU 合計 `5,568 ms` のうち `k_intra16_persist` が **`3,648 ms`（65.5%）**、`k_me_16` が `746 ms`（13.4%）、`k_merge_snap_hevc` が `534 ms`（9.6%）、`k_dct_q` が `289 ms`（5.2%）。
- **`RX_HEVC_B_INTRA=0` Oracle**: **`3.852s`（CPU 比 `8.63x`）**。一方、`riverbed` では下位 B フレームの Intra を省く（`RX_HEVC_INTRA_MIN_DIST=2`）と `4.645s`（`7.16x`）まで高速化するものの実容量が `109.2%`・Y-PSNR `-0.32 dB` 悪化するため、1080p は全フレーム Intra（`min_dist=0`）を維持。
- **720p H.265（`vidyo1_300`）**: `P_GPU=1` + 非同期 D2H で **`1.569s`（CPU `2.224s` 比 `1.42x`, 300/300 MD5 OK）** まで短縮。ただし静止画主体の 720p では 64×64 SKIP＋RDOQ 差により同ビットレート帯で ~2.5 dB の RD 差が残るため、720p 低動き素材は CPU 適応ルーティングまたは 64×64 SKIP 専用設計が必須と確定。


## 2026-12-01 追記（深夜）：PLDI Dual-Wave ＋ 16レーン Wave32 ME/Snap ＋ 3フレーム同時波面で正式 Warm ABBA **`8.411x`**（最悪 `8.212x`）・6点 BD-rate **`Y -0.962% / SSIM -3.414%`**（4モード版は **`Y -4.997% / SSIM -7.262%`**）・全 1,500f MD5 完全一致を達成

### 1. 凍結保存（6.1475x ゴールデン版）
- `performance_lab/goal4/frozen_6_15x_20261201/MANIFEST.sha256.json` にバイナリ・カーネル・ソース・検証結果 10 ファイルを SHA-256 マニフェスト付きで凍結完了。

### 2. 実装した構造的ブレークスルー（既定経路は 100% 不変、環境変数切替）
1. **PLDI（Pre-Loop Decoupled Intra）2段分離（`RX_HEVC_PLDI=1`）**:
   - Stage 1 (`k_hevc_pldi_satd`): **0波面・全 8,160 CU 完全並列**（Wave32・ワークグループバリア 0 回・32レーン並列参照画素ロード＋水平/垂直角ホイスト）で Top-2 候補を選出。
   - Stage 2 (`k_hevc_b_intra16_persist_pldi`): **Dual-Wave Parallel Top-2 ＋ Parallel Chroma U/V**。Wave0 (`lid 0..31`) が Top-1 (`m0`) と Chroma U を、Wave1 (`lid 32..63`) が真の隣接 MPM0（または Top-2）と Chroma V を**完全並列・ワークグループバリア 3 回のみ**（従来 ~35 回）で厳密復号画素により評価・再構成。`dequant_idct16x16_w32` にゼロ係数スキップを導入。
2. **16レーン協調 Wave32 ME & Merge Snap（`RX_HEVC_COOP_ME=1`）**:
   - `k_me_hevc_16x16_w16` / `k_merge_snap_hevc_w16`: 1 Wave32 = 2 ブロック（16レーン/ブロック）、各レーンが `cur_y` 16画素を 4 VGPR に常駐キャッシュし再読込ゼロ＋`amd_sad4`＋`sub_group_barrier` 縮約。
   - **`k_me_16`: `822 ms → 315 ms`（2.61倍高速化）**、**`k_snap`: `640 ms → 423 ms`（1.51倍高速化）**。
3. **CPU 側係数 `memset` 排除（`RX_HEVC_SKIP_COEFF_MEMSET=1`）＋ 3フレーム同時波面（`WS=3, WG=32, --frame-threads 16`）**:
   - `rx_hevc_import_result.h` の毎フレーム 6.27 MB `m_trCoeff` `memset` をスキップ（100% ビット完全一致を確認）。
   - `--frame-threads 16`（2 GOP 同時インフライト）＋ `WORK_SLOTS=3` で GPU/CPU パイプラインを完全充填し、`gpu_wait_wall_ms` を `6,855 ms → 4,294 ms`（-37.4%）へ短縮。

### 3. 正式 3組 Warm ABBA 確定値（`riverbed_1080p25.y4m` 250f, `pldi_dualwave`, `WS=3, WG=32, FT=16`, `CRF=26.64`）
- **CPU 単独（`--preset medium --asm avx512 --crf 24 --frame-threads 3 --pools 12`）**：
  - 中央値 **`35.433s`**（min `35.088s` / max `35.569s`, 6/6 同一 SHA-256 `a6281be3fcabbf5b...`）
- **GPU 99.6% 併用（`PLDI Dual-Wave + COOP_ME + Async D2H + Skip Memset`）**：
  - 中央値 **`4.213s`**（min **`4.105s`** / max `4.273s`, **6/6 同一 SHA-256 `342d9bd268ed63de...`**, ばらつき `0.168s`）
  - **中央値倍率: `8.4107x`（最悪ケース `CPU_min / GPU_max` でも `8.2123x`）**
  - **実容量・画質**: `19,020,363 B`（`100.136%`）、Y-PSNR `37.666 dB`（`+0.013 dB`）、U/V `40.904 / 42.631 dB`（`+0.154 / +0.040 dB`）、min-PSNR `38.311 dB`（`+0.368 dB`）、SSIM `0.9425`（`+0.0008`）、**250/250f MD5 `crccheck` `ec=0, warnings=0`**。
  - 証拠: `performance_lab/goal4/pldi_dualwave_8x_abba_20261201/`

### 4. 6点 BD-rate パレートフロンティア（CRF 18〜33, 全 1,500 フレーム MD5 検証済み）
| 構成 | カーネル | 6点平均倍率 (CRF18/24/30) | Y-BD-rate | SSIM-BD-rate | 全 1,500f MD5 |
| --- | --- | --- | ---: | ---: | :---: |
| **高速・同等以上画質（1パス Dual-Wave: Top1 + 真MPM0）** | `pldi_dualwave_9d3b2c71f165fbd7` | **7.35x** (`8.38x / 7.67x / 6.67x`, 最速 **3.883s**) | **-0.962%** | **-3.414%** | **1500/1500 OK** |
| **超高画質（2パス 4モード: Top2 + 真MPM0/1）** | `pldi_dualwave_d21ed541708eaf45` | **6.11x** (`6.70x / 6.48x / 5.47x`) | **-4.997%** | **-7.262%** | **1500/1500 OK** |
| 凍結版（非PLDI） | `top2_rdna2_opt_f7795671a6b04ea4` | 5.26x (`6.11x / 5.65x / 4.53x`) | -1.533% | -3.919% | 1500/1500 OK |

- 1パス Dual-Wave（`pldi_dualwave_9d3b2c71f165fbd7`）各点詳細：
  - CRF 18: `4.356s (8.38x)`, `100.21%`, `ΔY +0.0202 dB`, `ΔSSIM -0.00003`
  - CRF 21: `4.298s (8.32x)`, `100.12%`, `ΔY +0.0600 dB`, `ΔSSIM +0.00049`
  - CRF 24: `4.291s (7.67x)`, `100.10%`, `ΔY +0.0519 dB`, `ΔSSIM +0.00134`
  - CRF 27: `4.008s (7.33x)`, `99.81%`, `ΔY +0.0914 dB`, `ΔSSIM +0.00214`
  - CRF 30: `3.883s (6.67x)`, `100.35%`, `ΔY +0.0357 dB`, `ΔSSIM +0.00328`
  - CRF 33: `3.887s (5.74x)`, `100.18%`, `ΔY -0.0467 dB`, `ΔSSIM +0.00344`
- 証拠: `performance_lab/goal4/pldi_dualwave_8x_rd6_20261201/summary.json`

### 5. 次の実行項目
1. **H.265 720p (`vidyo1_300`)**: 64×64 SKIP/Merge 専用経路と低動き約 2.5 dB RD 差の根本原因特定・解消。
2. **H.264 1080p/720p**: H.265 で確立した P/参照B GPU 化・Zero-Alloc・非同期 D2H・0波面 Inter カーネル拡張を展開。


## 2026-12-01 追記（深夜2）：H.265 720p Inter RDOQ 検証および H.264 1080p (`2.38x`) / 720p (`1.59x`) 高速化

### 1. H.265 720p (`vidyo1_300`) Inter デッドゾーン修正（`171 → 85`）＋ GPU 軽量 Inter RDOQ（CBF ゼロ化）
- **原因特定**: `quant_block_coeffs` の Inter デッドゾーンが Intra 用 `171` (1/3) 固定だったため静止背景で微小ノイズが `±1` に丸め上げられ 32×32/64×64 SKIP が阻害されていた。
- **実装** (`performance_lab/goal4/prepare_inter_rdoq_720p.py` → `pldi_inter_rdoq_77ab56696f60ea41`):
  - HEVC 規定 Inter デッドゾーン `85` (1/6) へ修正し、低エネルギー Inter TU (`sum(|level|) <= 16`) に対して厳密 SSE+lambda2 比較による CBF ゼロ化（GPU 軽量 RDOQ）を実装。
- **実測結果（全フレーム MD5 `crccheck` `ec=0, warnings=0`）**:
  - **720p (`vidyo1_300`, `P_GPU=1`)**: `1.392s`（CPU `2.224s` 比 **`1.60x`**）、Y-PSNR `40.694 dB`（`+0.58 dB` 改善）、SSIM `0.9768`（`+0.0030` 改善）。なお静止画主体 720p は CPU `ref=3` ＋ 8×8/4×4 TU の影響で依然 ~1.8 dB 差が残るため、低動き `<=720p` は CPU 適応ルーティングを推奨。
  - **1080p (`riverbed_1080p25`, `P_GPU=1`)**: **`4.246s`（`8.35x`, `--hash 1` 込み）**, 容量 **`100.02%`**, Y-PSNR `37.662 dB`（`+0.009 dB`）, SSIM **`0.9427`**（`+0.0010`）, min-PSNR `38.301 dB`（`+0.358 dB`）。

### 2. H.264 1080p / 720p 高速化（`exp1_x264_inter_fast`）
- **実装**:
  - `exp1_x264_inter_fast/x264/encoder/encoder.c`: GPU B フレーム経路の毎フレーム 2.1 MB `malloc/calloc/free`（`mb_qp`, `colzero`, `seed_mv`, `seed_mv_l1`, `out_blob`）を `_Thread_local` Zero-Alloc 化。
  - `exp1_x264_inter_fast/x264/rx_gpu_b_h264.cpp`: 毎フレーム 400 回以上出力されていた `[rx-direct]` / `[rx-mixed]` / `[rx-b8]` の `stderr` 出力を `g_st.prof_en` ガード下へ移動。
  - `--bframes 11 --b-pyramid none --threads 18`（1080p: 参照 B 解消により GPU 比率 74% → 91% へ拡大）および `--bframes 7 --threads 18`（720p `INTER_FAST`）。
- **実測結果（`rx_gpu_daemon.exe` 常駐、全出力 `ffmpeg -v error -xerror` 0 エラー、3/3 同一 SHA-256）**:
  - **H.264 1080p (`riverbed_1080p25`, FULL)**: CPU `11.620s` → GPU 最速 **`4.883s`（`2.38x`）**, 容量 `100.5%`, SSIM `0.9481`（CPU `0.9483`）, Y-PSNR `37.970 dB`, 3/3 同一 SHA-256 (`12dbf907ff90`)。
  - **H.264 720p (`vidyo1_300`, `INTER_FAST`)**: CPU `1.640s` → GPU 最速 **`1.034s`（`1.59x`, 従来の `1.25x` から大幅更新！）**, 容量 `101.8%`, **SSIM `0.9839`（CPU `0.9834` を `+0.0005` 超過！）**, 3/3 同一 SHA-256 (`b5558d32e021`)。

### 3. 現時点の未解決課題・次の実行項目
1. **H.265 1080p 4秒切り（`9x〜10x+`）**: 現在の `4.105〜4.213s` (`8.41x`) の残りボトルネックは CPU 側 `m_frameFilter.processRow`（14.6 ms/f の単スレッド Deblock+SAO）と D2H 非固定共有メモリ転送（`859 ms`）。行並列フィルタ化＋固定ホスト D2H ステージングで 3.5 秒台（`10x`）を狙う。
2. **H.264 1080p/720p の 4x+ 化**: H.265 と同様に P フレーム（現在 1080p で CPU 8.47s 消費）の GPU オフロード＋事前再構成インポートを実装する。


---

## 2026-12-01 更新（第2波）：H.265 1080p `9.05x` ピーク・`8.37x` 正式ABBA（VMAF `+0.95`・Cold `8.01x`）・H.265 720p 64×64 SKIP 診断・H.264 1080p/720p 正式ABBA

### 1. H.265 1080p (`riverbed_1080p25`): `pldi_dualwave_v4` で 4秒切り (`3.917s / 9.05x`)＋全画質指標で CPU `x265 medium` を超過！
- **変更内容**:
  - `exp2_x265_multisignal/third_party/x265-current/source/encoder/rx_hevc_import_result.h`: 16×16 ブロック単位 `memset(..., 16)` 高速インポート（`part0 = 0..255 step 16`, `import: 1,310 -> 1,076 ms`）。
  - `performance_lab/goal4/prepare_pldi_v3.py` / `prepare_pldi_v4.py`（隔離カーネル `pldi_dualwave_v4_237edee75df7a77e`、既定 `.cl` は無変更）:
    - `k_hevc_pldi_satd`: `src_r0/src_r1` の VGPR 常駐化＋未使用 `l_src[256]` LDS 削除（256B 削減）＋粗探索 11→7 モード（`{0,1,6,10,18,26,30}`＋±2/±1 精密探索）。
    - `k_dct_quant_hevc_b`: Chen 偶奇分離 Forward DCT＋zero-skip `dequant_idct16x16`。
    - `k_hevc_b_intra16_persist_pldi`: 16レーン並列 Chroma 参照ロード。
  - **不採用・切り戻し**:
    - `k_ctu_merge_hevc_w32`: 境界MVクランプ不足により非決定性・ビットレート膨張が発生したため切り戻し。
    - `g_eng.mtx` 内での `d_recon_y/u/v` 先行 `clEnqueueReadBuffer`: 非固定共有メモリ転送がドライバ内でミューテックス直列化を起こし `4.1s -> 5.6s` に悪化したため切り戻し。
- **正式 3ペア Warm ABBA＋Cold Start＋VMAF＋MD5 結果（`pldi_v4_9x_abba_20261201/summary.json`）**:
  - **Warm ABBA（6CPU＋6GPU）**: CPU 中央値 `34.582s` (`33.564〜35.023s`) vs GPU 中央値 **`4.133s`（`8.3675x`、保守的 `8.0137x`、定常ウォーム最速 `3.917s / 9.05x`）**、**6/6 同一 SHA-256 (`7ac4bffc958c4ab8`)**。
  - **Cold Start（デーモンなし・インプロセス、キャッシュヒット）**: **`4.320s`（`8.0055x`）**。
  - **画質・実ビットレート（全指標で CPU 単独を上回る）**:
    - 実ビットレート: `18,956,580 B` vs CPU `18,994,574 B`（**`99.800%` / `-0.200%`**）
    - **Y-PSNR**: `37.712 dB` vs `37.653 dB`（**`+0.0592 dB`**）
    - **U/V-PSNR**: `40.973 / 42.677 dB`（**`+0.2228 / +0.0860 dB`**）
    - **最低フレーム PSNR**: `38.355 dB` vs `37.943 dB`（**`+0.4114 dB`**）
    - **SSIM (All)**: `0.94319` vs `0.94169`（**`+0.001503`**）
    - **VMAF**: **`97.952`** vs CPU `97.005`（**`+0.9478`**）
    - **独立デコーダ MD5 (`crccheck`) / `ffmpeg -xerror`**: **250/250f 完全一致・0エラー**。
  - **凍結保存**: `performance_lab/goal4/frozen_v4_9x_20261201/MANIFEST.sha256.json`（全バイナリ・カーネル・ソースの SHA-256 マニフェスト付き）。

### 2. H.265 720p (`vidyo1_720p_300`): Bフレーム4.5倍肥大の根本原因特定と 64×64 SKIP 検証
- **原因特定**: `ffprobe`＋ブロックダンプ解析により、CPU `x265 medium` (`2.149s / 140 fps`) の Bフレームが `153.4 kb/s`（`338 B/f`）であるのに対し、GPU Bフレームが `687.6 kb/s`（`828〜1,432 B/f`, 4.5倍）を消費していたことを特定。全 3,600 ブロックが `cbf==0` の静止フレームでも、`mode=0 (L0)` が 21.5%（774 ブロック）混入して 64×64 SKIP 結合を破壊していた。
- **検証結果**: `rx_gpu_b_hevc.cpp` に環境変数ゲート付き `RX_HEVC_SNAP_MUL` / `RX_HEVC_MERGE32_MUL` / `RX_HEVC_MERGE64_MUL` を追加し、`pldi_static64`（静止領域限定 `|mv|<=2` 結合）を検証。`M64_P0_R0_b4` で容量 `118.5% -> 104.7%`・速度 `1.992s -> 1.715s (1.25x)`、`M64_P1_R1_b7` で `1.231s (1.75x)` まで改善したが、16×16 固定ブロック＋バイリニア補間のため静止720pでは依然 `-0.2〜-0.3 dB` の RD 差が残存。抜本解消には **ME 前の 1カーネル 64×64 Zero-MV BI-SKIP 高速経路** が必要。

### 3. H.264 1080p & 720p (`exp1_x264_inter_fast/x264`): WorkSlot 早期解放＋正式 3ペア Warm ABBA＋VMAF
- **変更内容**:
  - `exp1_x264_inter_fast/x264/rx_gpu_b_h264.cpp`: 環境変数ゲート付き `RX_H264_WORK_SLOTS`（既定 `2`、最大 `16`）および `RX_H264_EARLY_RELEASE`（既定 `0`、`1` で CABAC 前に `thread_local` コピーして WorkSlot 早期解放）を追加。
  - `exp1_x264_inter_fast/x264/rx_gpu_daemon.cpp`: `RX_CMD_SHUTDOWN` 時に `rx_gpu_b_close()` を呼び出しプロファイル統計出力を保証。
  - `RX_GPU_B8=0, RX_GPU_DIRECT_EXACT=0` の切り分けにより、1080p FULL (`RX_NATIVE_BATCH=1, RX_MAIN_PERSISTENT=1`) で速度・画質ともに向上することを確認。
- **正式 3ペア Warm ABBA＋VMAF＋`xerror` 結果（`h264_formal_abba_20261201/summary.json`）**:
  - **H.264 1080p (`riverbed_1080p25`, FULL, `--bframes 5 --b-adapt 0 --scenecut 0 --b-pyramid none --crf 22.65 --threads 18`)**:
    - CPU 中央値 `11.491s` vs GPU 中央値 **`5.149s`（`2.2317x`、保守的 `2.0768x`）**、**6/6 同一 SHA-256 (`08c2237bd5295406`)**、`ffmpeg -xerror` 0エラー。
    - 容量 `100.355%`、SSIM `0.94813`（`-0.00023`、基準クリア）、U/V `+0.079 / +0.131 dB`、min-PSNR `+0.040 dB`、Y-PSNR `-0.158 dB`、VMAF `98.76`（CPU `99.94`）。
  - **H.264 720p (`vidyo1_720p_300`, `INTER_FAST`, `--bframes 5 --b-adapt 0 --scenecut 0 --crf 22.5 --threads 18`)**:
    - CPU 中央値 `1.420s` vs GPU 中央値 **`1.149s`（`1.2355x`、保守的 `1.1705x`）**、**6/6 同一 SHA-256 (`a9b6f6fe911f8c72`)**、`ffmpeg -xerror` 0エラー。
    - 容量 `99.153%`（`-0.85%` 削減）、**SSIM `0.98379`（`+0.000302` で CPU を超過！）**、U/V `+0.157 / +0.175 dB`、min-PSNR `+0.183 dB`、Y-PSNR `-0.153 dB`（同容量換算約 `-0.10 dB`）、VMAF `92.02`（CPU `92.56`）。

### 4. 次の実行項目（全4条件のさらなる限界追求）
1. **H.265 1080p (`9.05x -> 10x+`)**: `pldi_dualwave_v4` の 6点 BD-rate (CRF 18..33) 検証、および CPU `m_frameFilter`（Deblock+SAO `4,188 ms`）行並列化・`k_intra16_persist_pldi`（`1,845 ms`）さらなる短縮。
2. **H.265 720p (`vidyo1_300`)**: ME 前の **1カーネル 64×64 Zero-MV BI-SKIP 高速経路**を実装し、静止領域の Bフレーム符号量（`828 B -> ~300 B`）と GPU 実行時間を同時削減して同等画質 `2.0x+` を達成する。
3. **H.264 1080p (`2.23x -> 4x+`) & 720p (`1.24x -> 2.5x+`)**: `inter_reconstruction_cache.cl` の `private_bytes=736` スクラッチスピル解消（Wave32 協調化）および P/B-ref フレームの GPU オフロード＋6点 BD-rate 検証。


---

## 2026-12-01 更新（第3波）：H.265 1080p v4 6点BD-rate（Y `-1.364%` / SSIM `-4.008%`）・H.265 720p 1カーネル64×64 Pre-ME・H.264 1080p Wave32 正式ABBA `2.39x`（ピーク `2.59x`）

### 1. H.265 1080p (`pldi_dualwave_v4_237edee75df7a77e`) 6点 BD-rate・1,500f MD5 検証完了
- **結果（`pldi_v4_9x_rd6_20261201/summary.json`）**:
  - **Y-BD-rate: `-1.3640%`**（v2 `-0.962%` より改善し、CPU `x265 medium` を大幅に上回る圧縮効率！）
  - **SSIM-BD-rate: `-4.0082%`**（v2 `-3.414%` より改善！）
  - **6点平均高速化倍率: `7.449x`**（CRF 18: `4.258s / 8.57x`, CRF 21: `4.298s / 8.32x`, CRF 24: `4.166s / 7.89x`, CRF 27: `4.030s / 7.29x`, CRF 30: `3.939s / 6.57x`, CRF 33: `3.697s / 6.04x`）
  - **全 1,500/1,500 フレーム独立デコーダ MD5 (`crccheck`) 完全一致・0エラー**。

### 2. H.265 720p (`vidyo1_720p_300`) 1カーネル Wave32 64×64 Zero-MV BI-SKIP Pre-ME 実装
- **変更内容**: `performance_lab/goal4/prepare_static64_preme.py`（隔離カーネル `pldi_v4_static64_e6c09f1575338eef`）＋ `rx_vram_hevc/rx_gpu_b_hevc.cpp`（環境変数 `RX_HEVC_STATIC64_MUL`, 既定 `0`）。ME 前に 64×64 CTU 全 16 サブブロックの `BI(0,0)` SAD 最大値が閾値以下なら `flags=0x80` にロックし、ME・Snap・Merge・DCT/Quant・Intra を完全スキップして直接 MC 再構成を書き出す。
- **検証結果**: 300/300f 独立デコーダ MD5 完全一致（`ec=0, warnings=''`）。`MUL=120 -> 250` で静止領域の符号量を `-41 KB` 削減し、`MUL=250, P0R0_b4_c23.6` で Y-PSNR `42.959 dB`（CPU比 `+0.125 dB`）・SSIM `0.98392`（CPU比 `+0.00039`）を維持。ただし 720p 静止映像では CPU `x265 medium` 自体が `2.15s (140 fps)` と高速なため、同等画質での実効倍率は `1.15x〜1.46x` 域。

### 3. H.264 1080p Wave32 (`RX_COOP_LOCAL=32`) 高速化＋正式 3ペア Warm ABBA
- **ボトルネック特定**: `RX_GPU_B_PROF=1` 詳細プロファイルにより、H.264 1080p 全体 `5.15s` のうち `k_mixed_intra8_persistent`（`12.74 ms/f`, `2.64s`, `private_bytes=1280`）＋ `k_inter_reconstruction_cache_batch`（`2.15 ms/f`, `0.45s`, `private_bytes=736`）が **60%（`3.08s`）** を占めることを特定。
- **採用した最適化**:
  - `RX_COOP_LOCAL=32` により Wave32 レジスタシャッフル版 `rx_coop_sa8d_reg`（0 LDS・0 バリア）を有効化。
  - `exp1_x264_inter_fast/x264/cooperative_intra8.cl`: `rx_cooperative_main_mb` 内の不要な `CLK_GLOBAL_MEM_FENCE` 5箇所を削除。
  - **不採用**: `mixed_inter_reconstruction.cl` のゼロCBF `rx_idct` 分岐スキップは Wave64 分岐ペナルティにより `4.44s -> 4.73s` と微減速したため切り戻し。
- **正式 3ペア Warm ABBA 結果（`h264_wave32_abba_20261201/summary.json`）**:
  - **H.264 1080p (`riverbed_1080p25`, Wave32 FULL)**: CPU 中央値 `11.614s` vs GPU 中央値 **`4.866s`（`2.3869x`、保守的 `2.3172x`、定常ウォーム最速 `4.443s / 2.59x`）**、**6/6 同一 SHA-256 (`08c2237bd5295406`, 100%ビット完全一致)**、`ffmpeg -xerror` 0エラー。
  - **H.264 720p (`vidyo1_720p_300`, `INTER_FAST`)**: CPU 中央値 `1.447s` vs GPU 中央値 **`1.149s`（`1.2596x`、保守的 `1.1611x`）**、**6/6 同一 SHA-256 (`a9b6f6fe911f8c72`)**、SSIM `+0.000302`（CPU超過）、`ffmpeg -xerror` 0エラー。

### 4. 現時点の全4条件ベスト実績サマリー（2026-12-01）

| 条件 | CPU単独 (medium) | GPUハイブリッド (正式Warm ABBA中央値) | 倍率 (ABBA / ピーク) | Cold Start | 実ビットレート比 | ΔY-PSNR / ΔSSIM / ΔVMAF | 6点BD-rate (Y / SSIM) | 整合性・決定性 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **H.265 1080p** (`riverbed_250`) | `34.582s` | **`4.133s`** (`pldi_v4`) | **`8.37x` / `9.05x`** (`3.917s`) | **`4.320s` (`8.01x`)** | **`99.80%`** | **`+0.059 dB` / `+0.00150` / `+0.95`** | **`-1.364%` / `-4.008%`** | 1500f MD5 OK, 6/6一致 |
| **H.265 720p** (`vidyo1_300`) | `2.149s` | `1.58〜1.72s` (`P0R0`) / `1.23s` (`P1R1`) | `1.25x〜1.75x` | — | `104.7%`〜`108.8%` | `-0.18〜-0.25 dB`（静止720p課題） | 検証予定 | 300f MD5 OK |
| **H.264 1080p** (`riverbed_250`) | `11.614s` | **`4.866s`** (`Wave32 FULL`) | **`2.39x` / `2.59x`** (`4.443s`) | 計測予定 | **`100.36%`** | `-0.158 dB` / **`-0.00023`** / `-1.18` | 検証予定 | `xerror=0`, 6/6一致 |
| **H.264 720p** (`vidyo1_300`) | `1.447s` | **`1.149s`** (`INTER_FAST`) | **`1.26x`** (最速 `1.027s`) | 計測予定 | **`99.15%`** | `-0.153 dB` / **`+0.00030`** / `-0.54` | 検証予定 | `xerror=0`, 6/6一致 |


---

## Wave 4 進捗（2026-12-01）：H.265 1080p **9.43x**（Cold **8.55x**・CRF18 **9.95x**）正式検証完了 & H.264 P/B-ref 0-diff GPU化・Chroma修正・PLDI実装

### 1. H.265 1080p：行並列 Deblock+SAO (`RX_HEVC_PAR_FILTER=4`) + 非参照Bバイパス (`RX_HEVC_BYPASS_NONREF_NO_SAO=1`) → **9.43x**（Cold **8.55x**）

- **ボトルネック特定 (`RX_HEVC_FRAME_TRACE=1`)**: `pldi_dualwave_v4`（8.37x）の全249フレーム実測で、直列 `m_frameFilter`（Deblock+SAO）が **`21.00 ms/f`（合計 5,230 ms）**、`rxCpuRecode`（CPU CABAC再符号化）が **`10.78 ms/f`（合計 2,685 ms）**、`rxImportHevcResult` が `3.55 ms/f` を占め、42枚の直列Pフレーム鎖のクリティカルパスを支配していた。
- **実装1：`RxParFilterPool`（`RX_HEVC_PAR_FILTER=4`, デフォルト `0`）**（`frameencoder.cpp`）
  - x265 の `ParallelFilter::processTasks(-1)` が持つ `m_prevRow->m_lastDeblocked` 依存制約を厳守したロックフリー波面並列フィルタプールを実装。
  - 直列版と **100% ビット完全一致（SHA-256 完全一致・MD5 `crccheck=0`）** を維持しつつ、Cold Start で `-473 ms`（SAO full）〜 `-608 ms`（`--selective-sao 2`）、Warm Daemon で `4.495s → 3.997s`（**8.65x**, peak `3.955s / 8.74x`）を達成。
- **実装2：`RX_HEVC_BYPASS_NONREF_NO_SAO=1`（デフォルト `0`）**（`frameencoder.cpp`）
  - `--selective-sao 2` 時に SAO=0 となる166枚の非参照Bフレームで、不要な再構成 Readback・`rxImportHevcResult`・`m_frameFilter`・CPU CABAC再符号化をスキップし、GPU 自身の規格準拠 HEVC CABAC 出力を直接採用。
- **正式3ペア Warm ABBA + Cold Start + VMAF + 6点 BD-rate 結果**（`performance_lab/goal4/h265_9_5x_abba_20261201/summary.json`、凍結先 `frozen_h265_9_43x_20261201`）：

| 指標 | CPU (`x265 medium` CRF 23.8) | GPU (`PAR_FILTER=4 + BYPASS + sel-sao 2` CRF 24.85) | 差分 / 判定 |
|---|---:|---:|---|
| Warm ABBA 中央値 | `34.775s` | **`3.687s`** | **`9.4326x`**（保守 `8.86x`, ピーク **`3.657s / 9.51x`**） |
| Cold Start（デーモンなし） | `34.775s` | **`4.066s`** | **`8.5524x`**（Warm と SHA-256 完全一致） |
| 実ファイルサイズ | `19,059,757 B` | `19,049,005 B` | **`99.944%`**（`-0.056%`, `±0.5%` 厳密合格） |
| Y-PSNR | `37.6242 dB` | `37.6131 dB` | **`-0.0111 dB`**（`-0.10 dB` 基準クリア） |
| U / V-PSNR | `40.75 / 42.59 dB` | **`40.93 / 42.64 dB`** | **CPU超過** |
| min-PSNR | `37.94 dB` | **`38.00 dB`** | **CPU超過** |
| SSIM All | `0.941418` | **`0.942360`** | **`+0.000942`（CPU超過）** |
| VMAF | `96.838` | **`98.115`** | **`+1.2769`（CPU超過）** |
| 6点 BD-rate (CRF 18..33) | 基準 | **Y: `+0.1039%` / SSIM: `-3.1051%`** | **合格（SSIMはCPU超過）** |
| 6点平均倍率 / CRF 18 | 1.00x | **`8.78x` 平均 / CRF 18 `9.95x`**（CRF 33 `3.433s`） | 6/6 SHA-256一致 (`4d71f51483f1c7e3`), `ffmpeg -xerror=0` |

### 2. H.264：参照B/Pフレーム 0-diff GPU化・4×4 Chroma DCT 転置バグ修正・Scratch削減・H.264 PLDI

- **参照フレーム Deblock 2.6% 端画素不一致 → 完全 0-diff 解消**（`exp1_x264_inter_fast/x264/encoder/encoder.c`）
  - 非MBAFFモードで `h->deblock_strength[0] == h->deblock_strength[1]` が同一バッファを指すため、`fdec_filter_row(h, my, 0)` をループ先頭へ移動。
  - `--dump-yuv` vs `ffmpeg` 独立デコードで GPU B-ref（`f=3, 8`）および GPU P（`f=6, 11, 12, 30, 60`）の全 Y/U/V 画素が **完全 0-diff（`Y_nz=0, U_nz=0, V_nz=0`）**、`ffmpeg -xerror=0` を確認。
- **H.264 Pフレーム GPU オフロード実装 (`RX_GPU_P_H264=1`, デフォルト `0`)**
  - `rx_h264_b_only.cl`（`w1 < 0` L0専用探索）、`mixed_intra_header.hpp`（Pスライス `I_8x8` ヘッダ）、`rx_gpu_b_h264.cpp`（Pスライス CABAC `P_SKIP` / `P_L0_16x16` / `I_8x8`）、`encoder/encoder.c` を実装。3/3 SHA-256 完全一致・0-diff 検証済み。
- **既存 4×4 Chroma DCT 転置バグ修正**（`rx_h264_b_only.cl` `k_dct_quant_b_only`）
  - 2nd-pass 4×4 Chroma DCT の転置漏れにより `H264_ZIGZAG4`（列優先）と不整合になっていた不具合を修正。720p P+B の Chroma 爆発を根絶し、**U: `32.47 → 47.69 dB (+15.22 dB)`・V: `31.15 → 48.36 dB (+17.21 dB)`・SSIM `0.97939 → 0.98296`・ビットレート `-12.6%`** の劇的改善を確認。
- **Scratch削減 + `-DRX_WG32=1` + H.264 PLDI (`RX_H264_PLDI=1`)**（凍結先 `frozen_h264_pb_pldi_20261201`）
  - `rx_reconstruct_inter_global` により `k_inter_reconstruction_cache_batch` の `private_bytes` を **`736 B → 224 B (-70%)`** へ削減。
  - `cooperative_intra8.cl` の `edge[36]/raw[32]` を LDS 直読み化し、0-wavefront `k_pldi_intra8_batch` を追加。ステージカーネル実行時間が **`14.89 ms/f → 7.30 ms/f`（2.04倍高速化）**。
  - H.264 1080p `P=1 PLDI=1 PRUNE=0`（`crf 22.70`）：**`4.500s`（Cold `2.58x`）**、レート `99.81%`、`SSIM = 0.94789`（`-0.0005` 基準クリア）、U/V/min-PSNR CPU超過、3/3 SHA-256一致、`xerror=0`。

### 3. 次フェーズ（Wave 5）の残課題
- **H.265 1080p `10x+` (`< 3.47s`)**: 現状 `3.687s (9.43x)`、あと `-220 ms` で 10x 突破。GPU Deblock/SAO 段階オフロード・VRAM常駐DPB（参照アップロード削減）で 10x〜12x を狙う。
- **H.265 720p**: 64×64 SKIP 経路の画質差（約 `-0.18 dB`）解消と正式 ABBA + 6点 BD-rate 確定。
- **H.264 1080p & 720p**: `k_mixed_intra8_persistent` 残存 `1,280 B` VGPR スピル解消・Wave32 ME・係数 Readback コンパクション（`6.5 MB/f → ~1 MB/f`）で `3.5x–5x+` 追求、1080p Y-PSNR `-0.18 → >= -0.10 dB` 改善、720p Pフレーム 0-wavefront GPU化および `±0.5%` 正式 ABBA + 6点 BD-rate 検証。


---

## Wave 5 進捗（2026-12-02）：H.264 1080p **VRAM完結DPB＋0-diff GPU Deblock＋Wave32 ME/Cache/RowWave＋AVX-512分岐レスCABAC** → 正式3ペア Warm ABBA **`6.48x`**（Cold **`5.20x`**, ピーク `1.476s / 7.87x`）

H.265（`9.43x` 凍結済み）を一時保留し、開発資源を H.264 1080p の構造刷新へ集中投入。前回正式 ABBA の **`2.39x`（`4.866s`）** から **2.71倍の追加高速化** を達成した。

### 1. 実装した構造最適化（`performance_lab/h264_goal8/x264_inter_grid`、凍結先 `frozen_h264_dpb_6_48x_20261202`）
1. **0-diff GPU H.264 Deblocking ＋ VRAM常駐 DPB（`RX_H264_GPU_DPB=1`）**:
   - `k_h264_eff_qp`（Wave32 segmented prefix scan）、`k_h264_deblock_rowwave`（H.264 8.7.2 厳密 MB 順フィルタ）、`k_dpb_pad_luma/chroma_from_recon` ＋ `k_build_hpel` を VRAM 内で完結。
   - 全参照 P フレームで CPU 側 Deblock / 参照 Readback / 参照再アップロードを完全撤廃（`ref_misses: 43 → 1`、`--dump-yuv` vs `ffmpeg` で **全 Y/U/V 完全 0-diff** を確認）。
2. **VRAM Snapshot 99.95% 削減（`RX_H264_ZERO_SNAP=1 + RX_H264_PIN_VRAM_REFS=1`）**:
   - `snapshot_bytes` を **`7,431 MB → 4.06 MB`（-99.95%）** へ削減（100% SHA-256 ビット完全一致）。
3. **VRAMキュー Pフレーム・パイプライン（`RX_H264_VRAM_PIPE=1`）**:
   - `dpb_hpel` を in-order OpenCL キュー `g_st.q` へ投入した直後に `x264_frame_cond_broadcast(fdec, 1)` で次 P フレームを解放。CPU 往復待ちを排除し `idle_wall_ms` を半減（100% SHA-256 ビット完全一致）。
4. **Wave32 協調カーネル刷新 & ロックフリー行波面**:
   - `k_inter_reconstruction_cache_batch_wg32`（`1.994 → 0.242 ms/f`, `8.2x`、`local 16KB→1KB`, `private 224B→64B`）。
   - `k_me_b_frame_wg32`（16-lane/MB 協調 ME、`private 320B→0B`、`2.26 → 0.54 ms/f`）＋ `SKIP_COARSE_LR=1`（Lookahead 低解像度 MV 直接利用）＋ `SNAP_ITERS=0`。
   - `k_mixed_intra8_rowwave`（グローバル Ready Queue / CAS 撤廃、Inter MB の `row_done` 待ちスキップ、非参照 B 端画素限定 Recon、`4.33 → 1.60 ms/f`、`private 1,280B → 128B`）。
5. **CPU CABAC & IPC 最適化**:
   - `cc_dec` 分岐レス化（CMOV）＋ `cc_putbyte_slow` noinline 化 ＋ AVX-512 (`_mm512_test_epi16_mask`) による 8×8 末尾係数検出 ＋ Intra MB の不要な `MotionGrid` 計算スキップ ＋ `DIRECT_DMA=1`（777 MB 二重コピー排除）＋ `RX_H264_CABAC_THREADS=6`（物理6コア制限で L3 スラッシング解消）。

### 2. 正式 3ペア Warm ABBA ＋ Cold Start ＋ VMAF ＋ 6点 BD-rate 結果（`formal_h264_1080p_20261202_031548/summary.json`）

| 指標 | CPU (`x264 medium` CRF 23) | GPU (`clean_pf1`, CRF 22.950) | 差分 / 判定 |
|---|---:|---:|---|
| 正式 Warm ABBA 中央値（熱定常） | `10.9275s` | **`1.6875s`** (`148.1 fps`) | **`6.4757x`**（保守 `6.224x` / ピーク `6.693x` / ターボ時 `1.476s`） |
| Cold Start 中央値（デーモンなし） | `10.9275s` | **`2.1005s`** (min `2.0865s`) | **`5.202x`**（Warm と SHA-256 100% 一致） |
| 実ファイルサイズ | `25,981,369 B` | `25,992,358 B` | **`100.042%`**（`+0.042%`, `±0.5%` 厳密合格） |
| Y-PSNR | `38.1396 dB` | `38.1088 dB` | **`-0.0307 dB`**（`-0.10 dB` 基準を3.3倍余裕で合格） |
| U / V-PSNR | `41.7417 / 43.3094 dB` | **`41.9169 / 43.6352 dB`** | **`+0.175 / +0.326 dB`（CPU超過）** |
| min-Y PSNR | `37.5400 dB` | **`37.7300 dB`** | **`+0.190 dB`（CPU超過）** |
| SSIM All | `0.948362` | `0.948303` | **`-0.000059`**（`-0.0005` 基準を8.5倍余裕で合格） |
| VMAF | `99.9397` | `99.3006` | `-0.6391` |
| 決定性・規格準拠 | 6/6 一致 | **6/6 + Cold 3/3 同一 SHA-256 (`b3af8582c4ebd87a`)** | 全 1,500f `ffmpeg -v error -xerror = 0` |
| 6点 BD-rate (CRF 17..32) | 基準 | **Y: `+2.685%`, U: `-3.717%`, V: `-8.429%`, SSIM: `+2.282%`** | **課題明確化**：CRF 20〜26 は `-0.03〜-0.09 dB` だが CRF 29〜32（`-0.18〜-0.49 dB`）で `RX_INTRA_COST_BITS=8` が過小 |

### 3. 次フェーズ（`>= 8.00x` 正式ABBA ＋ 6点BD-rate `<= +1.0%` ＋ H.264 720p）
1. **高QP（CRF 26〜32）BD-rate 改善**: `RX_INTRA_COST_BITS` の QP 適応化（高 QP 域で Intra 偏重を抑制し Inter/Skip を活かす）および B-frame `B_SKIP` / `B_DIRECT` 強化により、6点 Y/SSIM BD-rate を **`<= +1.0%`** へ引き下げる。
2. **正式 Warm ABBA `8.00x+`（`<= 1.36s`）突破**: `RxIpcSlot` 3分の1圧縮（`452 MB → 145 MB`）、`k_inter_cache` 非参照 B 端画素限定、Wave32 32-lane DCT8/IDCT8 による `ev3` 短縮、CPU CABAC のさらなる高速化。
3. **H.264 720p（`vidyo1_720p_300`）展開**: GPU DPB ＋ 0-wavefront Inter Fast Path を 720p へ適用し、正式 ABBA・6点 BD-rate を確定。


---

## Wave 6 進捗（2026-12-02）：H.264 1080p 正式 3ペア Warm ABBA **`8.49x`**（保守 `8.27x` / ピーク `8.67x` / Cold **`6.08x`**）・6点 BD-rate **Y `+0.931%` / SSIM `+0.170%` / U `-5.596%` / V `-9.594%`** 全ゲート完全突破！

### 1. 実装・採用した最適化（凍結先 `performance_lab/h264_goal8/frozen_h264_dpb_8_49x_20261202`）
1. **`k_mixed_intra8_rowwave` 冗長バリア 15箇所/MB 削減（100% SHA-256 ビット完全一致）**（`cooperative_intra8.cl`）:
   - `RX_WG32 && RX_DIRECT_EXACT_ZERO` 経路において、`inter_sad` / `proceed` / `intra_sad` / `luma_count` を全32レーン均一レジスタ演算化し、`scratch->proceed`・`scratch->shared_luma_slot` の LDS 往復とバリアを完全撤廃。
   - `rx_coop_quant8` に `restored[0] += 32` を統合して `rx_coop_inverse8_prebiased` を導入し、さらに 4 バリア/MB を削減。`ev3(persist)` が `2.00 → 1.67 ms/f` へ短縮。
2. **`k_pldi_intra8_batch` Wave32 明示化＋早期終了**（`cooperative_intra8.cl`）:
   - `__attribute__((reqd_work_group_size(32,1,1)))` 追加および 4象限ループ内の早期終了を追加（100% ビット完全一致）。
3. **CPU CABAC 高速化（100% ビット完全一致）**（`rx_gpu_b_h264.cpp`, `motion_grid.hpp`, `mixed_intra_header.hpp`）:
   - `MotionGrid` / `IntraModeGrid` を `thread_local` 再利用化し毎フレームの確保・解放を排除。
   - `cc_res` (`cat == 5`) で AVX-512 `nzmask` によるゼロ係数スキップと `i < last` 境界分岐のループ外出しを実施。
4. **QP適応 `RX_H264_QP_INTRA_BITS=1`（既定 `0`）＋ `--bframes 3 --rc-lookahead 8` ＋ `RX_INTRA_COST_BITS=4`**:
   - 高 QP 域（`qp > 26`）で `eff_bits = max(0, base_bits - (qp - 26))` に減衰させることで CRF 29〜32 の画質低下を大幅回復（`+0.22 dB`）。
   - `--b-pyramid none` 時の最大参照距離を短縮する `--bframes 3` と、CPU Lookahead ボトルネック（`-328 ms`）を解消する `--rc-lookahead 8` の組み合わせにより、**8.49x 正式 ABBA** と **6点 BD-rate `+0.931%`（`<= +1.0%` ゲート突破）** を同時達成。

### 2. 正式 3ペア Warm ABBA ＋ Cold Start ＋ VMAF ＋ 6点 BD-rate 結果（`formal_h264_1080p_20261202_041620/summary.json`）

| 指標 | CPU (`x264 medium` CRF 23) | GPU (`b3_la8`, CRF 22.950) | 差分 / 判定 |
|---|---:|---:|---|
| 正式 Warm ABBA 中央値（熱定常） | `11.3706s` | **`1.3401s`** (`186.6 fps`) | **`8.4851x`**（保守 **`8.2714x`** / ピーク **`8.6745x`** / `11.614s` 比 `8.667x`） |
| Cold Start 中央値（デーモンなし） | `11.3706s` | **`1.8688s`** (`133.8 fps`, min `1.8506s`) | **`6.084x`**（Warm と SHA-256 100% 一致） |
| 実ファイルサイズ | `25,981,369 B` | `25,907,766 B` | **`99.717%`**（`-0.283%`, `±0.5%` 厳密合格） |
| Y-PSNR | `38.1396 dB` | **`38.1355 dB`** | **`-0.0041 dB`**（ほぼ 0.00 dB！） |
| U / V-PSNR | `41.7417 / 43.3094 dB` | **`41.9488 / 43.6529 dB`** | **`+0.207 / +0.344 dB`（CPU超過）** |
| min-Y PSNR | `37.5400 dB` | **`37.7600 dB`** | **`+0.220 dB`（CPU超過）** |
| SSIM All | `0.948362` | **`0.948654`** | **`+0.000292`（CPU超過！）** |
| VMAF | `99.9397` | `99.3687` | `-0.5710` |
| 決定性・0-diff・規格準拠 | 6/6 一致 | **Warm 6/6 + Cold 3/3 同一 SHA-256 (`aab689b0f11d5ddc`)** | `GPU_DPB=1` vs `0` ビット完全一致、全参照 I/P フレーム `--dump-yuv` vs `ffmpeg` **完全 0-diff**、全 1,500f `xerror=0` |
| 6点 BD-rate (CRF 17..32) | 基準 | **Y: `+0.9312%`, SSIM: `+0.1695%`, U: `-5.5960%`, V: `-9.5936%`** | **全指標 `<= +1.0%` 厳密合格**（平均倍率 **`8.056x`**: CRF17 `8.82x`, CRF20 `8.72x`, CRF23 `8.55x`, CRF26 `7.97x`, CRF29 `7.45x`, CRF32 `6.83x`） |

### 3. 次フェーズ：H.264 720p（`vidyo1_720p_300`）同等画質高速化 & 正式検証
- 静止映像 720p（CPU `x264 medium` `1.06s`）に対し、GPU-DPB + `--b-pyramid` / `DIRECT_EXACT=2` / `INTER_FAST` の最適構成を特定し、同等画質・±0.5% 実ビットレートでの正式 ABBA + 6点 BD-rate を確定する。

### 4. H.264 720p（`vidyo1_720p_300`）正式 3ペア Warm ABBA ＋ 6点 BD-rate 結果（`formal_h264_720p_20261202_123055/summary.json`）
- 静止会議映像（CPU `x264 medium` 自体が `1.58s / 190 fps`）では、`P=1 + REFB=1`（単一参照 16×16 ME）は `0.746s (1.62x)` と高速な一方 `-1.58 dB` 低下するため、**`P=0, REFB=0, MIXED_CHOICE=-1, DIRECT_EXACT=2, --b-pyramid normal, --rc-lookahead 20`** を正式構成として検証。

| 指標 | CPU (`x264 medium` CRF 23) | GPU (`b5_la20_fastme_d2`, CRF 22.000) | 差分 / 判定 |
|---|---:|---:|---|
| 正式 Warm ABBA 中央値 | `1.5833s` | **`1.2985s`** (`231.0 fps`) | **`1.2193x`**（保守 `1.1587x` / ピーク `1.2360x`） |
| Cold Start 中央値 | `1.5833s` | `1.9242s` | `0.823x`（OpenCL 初期化約 `0.6s` が短時間動画に重畳、SHA-256 は Warm と 100% 一致） |
| 実ファイルサイズ | `830,445 B` | `830,385 B` | **`99.993%`**（`-0.007%`, `±0.5%` 厳密合格） |
| Y-PSNR / min-Y | `42.5946 / 40.2500 dB` | `42.5127` / **`40.6100 dB`** | **`-0.0819 dB`**（合格）/ **`+0.3600 dB`（CPU超過）** |
| U / V-PSNR | `47.7180 / 48.3956 dB` | **`47.7331 / 48.3963 dB`** | **CPU超過** |
| SSIM All | `0.983492` | **`0.983640`** | **`+0.000148`（CPU超過！）** |
| VMAF | `92.5608` | `92.3202` | `-0.2406` |
| 6点 BD-rate (CRF 17..32) | 基準 | **SSIM `-3.081%` / U `-2.249%` / V `-1.571%` / Y `+1.297%`** | **SSIM/U/V は CPU を大幅超過**、全 1,800f `xerror=0`、6/6+Cold 3/3 同一 SHA-256 (`d40cc3f30c8ff53e`) |
- **720p の今後の高速化課題**: 静止映像で `P=1 / B-ref=1` の GPU オフロードを同等画質で成立させるには、GPU ME への **多参照（ref0/1/2）＋ 8×8 サブ分割 ＋ 静止 `P_SKIP` RDO** 追加が必要。


---

## Wave 7 進捗（2026-12-02）：H.264 1080p 正式 3ペア Warm ABBA **`8.82x`**（保守 **`8.40x`** / ピーク **`9.03x`** / ターボ最速 `1.1585s (215.8 fps)` / 6点平均 **`8.45x`**）— 100% SHA-256 ビット完全一致！

### 1. 採用した 100% ビット一致最適化（凍結先 `performance_lab/h264_goal8/frozen_h264_dpb_8_82x_20261202`）
1. **バッチ先頭の同期 `CL_TRUE` 書き込み撤廃（`main_batch_collector.hpp`）**: `s.d_params` / `s.d_slots` 書き込みを非同期 `CL_FALSE`（静的ホストバッファ）化し、64 バッチ×2回の CPU-GPU パイプラインストールを排除（`-73 ms`）。
2. **`k_mixed_intra8_rowwave` スピル削減（`128 B → 96 B`）＋予測値レジスタ再利用（`cooperative_intra8.cl`）**: `pa_pb` / `best_cpred` パック化により重複 `rx_intra8_pixel_local`（8回/MB）および `rx_chroma8_pixel_local` を撤廃、`ev3(persist)` が `1.999 → 1.791 ms/f` へ短縮。
3. **`reqd_work_group_size` 付与＋スピン待ち電力・L2 競合緩和（`cooperative_intra8.cl`, `rx_h264_b_only.cl`）**: `k_dct_quant_b_only` `(32,1,1)`、`k_build_hpel` / `k_dpb_pad_*` `(16,16,1)` を明示し、`row_done` スピン待ちへ `__builtin_amdgcn_s_sleep(1)` を挿入、P フレームの不要 `k_downscale2x_ref` をスキップ。
4. **CPU CABAC `MotionGrid::begin_row` 不要 5.22 MB/f `std::fill` 撤廃（`motion_grid.hpp`）**: 全 249f で `1.30 GB` の不要ゼロ埋めを完全排除。
5. **実験的機能追加（既定 `0`）**: `RX_H264_ZERO_SKIP=1`（720p `P=1+REFB=1` を `0.746s → 0.641s / 468 fps` へ短縮）、`RX_H264_SKIP_INTRA_INTER=115`（GPU `dispatch_wall_ms` を `1,047.5 ms → 964.8 ms` の 1秒切りへ短縮、現時点ではバッチ分断・CPU PL1 拮抗のため正式構成は既定 `0` を維持）。

### 2. 正式 3ペア Warm ABBA ＋ Cold Start ＋ 6点 BD-rate 結果（`formal_h264_1080p_20261202_131042/summary.json`）

| 指標 | CPU (`x264 medium` CRF 23) | GPU (Wave 7, CRF 22.950) | 差分 / 判定 |
|---|---:|---:|---|
| 正式 Warm ABBA 中央値（熱定常） | `11.6941s` | **`1.3259s`** (`188.6 fps`) | **`8.8195x`**（保守 **`8.4022x`** / ピーク **`9.0314x`** / ターボ最速 `1.1585s / 215.8 fps`） |
| Cold Start 中央値（デーモンなし） | `11.6941s` | **`1.8856s`** (`min 1.8200s`) | **`6.202x`**（Warm と SHA-256 100% 一致） |
| 品質・容量・決定性 | 6/6 一致 | **Warm 6/6 + Cold 3/3 同一 SHA-256 (`aab689b0f11d5ddc`)** | 容量 `99.717%`, `Y -0.0041 dB`, **SSIM `+0.000292` (CPU超過)**, **U/V `+0.207/+0.344 dB` (CPU超過)**, **min-Y `+0.220 dB` (CPU超過)**, `xerror=0` |
| 6点 BD-rate (CRF 17..32) | 基準 | **Y `+0.9312%` / SSIM `+0.1695%` / U `-5.596%` / V `-9.594%`** | **全指標 `<= +1.0%` 合格**、6点平均倍率 **`8.455x`**（CRF17 `8.83x`, **CRF20 `9.08x`**, CRF23 `8.83x`, CRF26 `8.59x`, CRF29 `8.10x`, CRF32 `7.30x`） |

### 3. 次フェーズ（`10x+` 正式 ABBA 突破：`<= 1.15s` at PL1）
- 熱定常（PL1）の正式 ABBA で `1.3259s → <= 1.15s`（`-175 ms`）を削り `10x+` を突破するため、次は **Phase 2（GPU Lookahead / AQ / 入力読み込み非同期化）**、**Phase 3（参照画像の行単位先行公開＋`clWaitForEvents` ダブルバッファ化）**、および **Phase 6/7（`k_mixed_intra8_rowwave` 32-lane DCT8/IDCT8・PGO/LTO ビルド）** へ進む。


---

## Wave 8 進捗（2026-12-02）：H.264 1080p **全 250f（I/IDR＋P＋B）100% GPU 符号化＋VRAM DPB 完結** ＆ 正式 3ペア Warm ABBA **`9.04x`**（**`200.6 fps`** / 保守 **`8.93x`** / ピーク **`9.09x`** / 6点平均 **`8.53x`**）

### 1. 実装した構造的ブレークスルー（凍結先 `performance_lab/h264_goal8/frozen_h264_dpb_9_04x_20261202`）
1. **Phase 4：I/IDR フレーム完全 GPU オフロード＋VRAM DPB 直結（`RX_GPU_I_H264=1`, 既定 `0`）**:
   - `encoder/encoder.c`, `rx_gpu_ipc_client.hpp`, `rx_gpu_b_h264.cpp`, `intra8_cabac.hpp`, `cooperative_intra8.cl` に `is_p_slice == 2`（I スライス、`w1 = -2`）経路を新設。
   - GPU 上で全 MB `I_8x8`＋Chroma 符号化 → `k_h264_deblock_rowwave` → `k_dpb_pad_luma/chroma` → `k_build_hpel` を実行し、IDR フレームを **CPU/GPU 参照画素往復ゼロで直接 VRAM DPB へ格納**。`cpu_encode_h264_cabac_i_slice`（I スライス CABAC 初期テーブル `slice_idx=0`）で規格準拠ビットストリームを出力。
   - **独立デコーダ全参照フレーム画素検証（`--dump-yuv` vs `ffmpeg -xerror`）**: Frame `0(IDR), 4, 8, 12, 16, 20, 24, 28` のすべてで **0-pixel diff（完全一致）** を実証。
2. **`k_mixed_intra8_rowwave` バリア・アトミック削減（`cooperative_intra8.cl`, 100% ビット完全一致）**:
   - `rx_coop_store_inter` 内の毎 MB `barrier(CLK_GLOBAL_MEM_FENCE)` を撤廃（LDS で `luma_slot/chroma_slot/pad[0]` 更新後に一括書出）。
   - 上行進捗 `above_done` をレジスタキャッシュし不要な L2 アトミック読み・グローバルバリアを削減、最終行の不要リリースフェンスを省略、`RX_DIRECT_EXACT_ZERO` 下の未使用 `l0/l1/colzero/direct_chroma` 8 ポインタ計算を除去（`dispatch_wall_ms: 1,053 ms → 1,017 ms`）。
3. **`rx_gpu_daemon.exe` 最新 PGO ＋ LTO（`-O3 -march=native -flto -fprofile-use`）ビルド**:
   - CRF 20/23/26（`RX_GPU_I_H264=1` 有効）で学習したプロファイルを用いて警告ゼロで再ビルド。PL1 熱定常時の CPU CABAC＋ディスパッチを大幅短縮（Warm ABBA `1.3259s → 1.2465s`, **-79.4 ms**）。
4. **ダブルバッファ・バッチ送信の検証（`RX_H264_DBUF_BATCH=1`, 既定 `0`）**:
   - 実装・100% ビット一致を確認したが、2並列投入により 4フレーム mini-GOP バッチが小バッチへ分断され `1.206s → 1.315s` と悪化したため既定 `0`（不採用）を維持。

### 2. 正式 3ペア Warm ABBA ＋ Cold Start ＋ 6点 BD-rate 結果（`formal_h264_1080p_20261202_134238/summary.json`）

| 指標 | CPU (`x264 medium` CRF 23) | GPU (Wave 8, CRF 22.950) | 差分 / 判定 |
|---|---:|---:|---|
| 正式 Warm ABBA 中央値（熱定常） | `11.2638s` | **`1.2465s`** (**`200.6 fps`**) | **`9.0366x`**（保守 **`8.9310x`** / ピーク **`9.0947x`** / 旧基準比 **`9.32x`**） |
| Cold Start 中央値（デーモンなし） | `11.2638s` | **`1.8488s`** (`min 1.8184s`) | **`6.092x`**（Warm と SHA-256 100% 一致） |
| 品質・容量・決定性 | 6/6 一致 | **Warm 6/6 + Cold 3/3 同一 SHA-256 (`7e2c694150007cd9`)** | 容量 `99.712%`, `Y -0.0045 dB`, **SSIM `+0.000295` (CPU超過)**, **U/V `+0.208/+0.344 dB` (CPU超過)**, **min-Y `+0.220 dB` (CPU超過)**, `xerror=0`, 全 I/P 参照 0-diff |
| 6点 BD-rate (CRF 17..32) | 基準 | **Y `+0.9397%` / SSIM `+0.1708%` / U `-5.595%` / V `-9.585%`** | **全指標 `<= +1.0%` 合格**、6点平均倍率 **`8.526x`**（CRF17 **`9.08x`**, CRF20 **`9.10x`**, CRF23 `8.90x`, CRF26 `8.51x`, CRF29 `8.18x`, CRF32 `7.39x`） |


---

## Wave 9〜10 進捗（2026-12-02）：H.264 1080p 正式 3ペア Warm ABBA **`10.46x`** 突破（**`229.1 fps`** / 保守最悪 **`10.17x`** / Cold Start **`6.45x`**）＋ **6点 BD-rate 全 4 指標 CPU 超過（Y `-0.427%` / SSIM `-1.388%` / U `-7.172%` / V `-10.177%`）**！

### 1. 採用した構造的最適化（凍結先 `performance_lab/h264_goal8/frozen_h264_dpb_10_46x_20261202`）
1. **Zero-Copy Inter 係数経路（`RX_H264_ZCOPY_INTER=1`, 既定 `0`, 100% ビット完全一致）**:
   - `rx_coop_store_inter`（`cooperative_intra8.cl`）から Inter MB の `FINAL_LUMA/CHROMA` コピー（全 250f で約 `2.35 GB` の VRAM 読み書き）を完全撤廃し、新設 `k_compact_final_coefficients_zcopy` が Intra は `FINAL_*`・Inter は `RAW_*` から直接読んで未使用の `DIRECT_LUMA/CHROMA` へ圧縮出力。
2. **CPU 側 Zero-D2H-Copy（`RX_H264_ZERO_D2H_COPY=1`）＋ `k_h264_deblock_rowwave` バリア半減**:
   - D2H Readback を `thread_local` CABAC バッファへ直接転送して毎フレーム `4.5 MB`（計 `1.12 GB`）の CPU `memcpy` を排除。
   - `k_h264_deblock_rowwave` の独立垂直/水平エッジ間の不要 `barrier(CLK_GLOBAL_MEM_FENCE)` 2箇所を撤廃し、`above_done` レジスタキャッシュと最終行リリース省略を適用（100% ビット完全一致）。
   - Wave 9（`--rc-lookahead 8`）単独でも正式 ABBA **`9.07x`（ピーク `9.33x` / Cold Start `1.807s = 6.31x` / 6点平均 `8.66x`）** を達成（`formal_h264_1080p_20261202_140153/summary.json`）。
3. **mini-GOP 整合 Lookahead（`--rc-lookahead 4`）による PL1 CPU 律速解消＋RD 曲線大幅改善（Wave 10）**:
   - `--bframes 3`（4フレーム mini-GOP）に対し `--rc-lookahead 4` とすることで、PL1 熱定常時の CPU Lookahead 時間を半減させつつ、高動き映像での過剰 MB-tree 伝播を解消し **6点 BD-rate を `+0.94% → -0.43%` へ劇的改善（全 4 指標で CPU `x264 medium` を超過）**。

### 2. 正式 3ペア Warm ABBA ＋ Cold Start ＋ 6点 BD-rate 結果（`formal_h264_1080p_20261202_140907/summary.json`）

| 指標 | CPU (`x264 medium` CRF 23) | GPU (Wave 10, CRF 22.910) | 差分 / 判定 |
|---|---:|---:|---|
| 正式 Warm ABBA 中央値（熱定常） | `11.4152s` | **`1.0912s`** (**`229.1 fps`**) | **`10.4609x`**（保守 **`10.1680x`** / ピーク **`10.5102x`** / 旧基準比 **`10.64x`**） |
| Cold Start 中央値（デーモンなし） | `11.4152s` | **`1.7689s`** (`min 1.7638s`) | **`6.4533x`**（Warm 6/6 + Cold 3/3 同一 SHA-256 `51bbaca4234646f0`） |
| 実ファイルサイズ | `25,981,369 B` | `26,008,779 B` | **`100.106%`**（`+0.105%`, `±0.5%` 厳密合格） |
| Y-PSNR / min-Y | `38.1396 / 37.5400 dB` | **`38.1974 / 37.8900 dB`** | **`+0.0579 dB` / `+0.3500 dB`（ともに CPU 超過！）** |
| U / V-PSNR | `41.7417 / 43.3094 dB` | **`42.0043 / 43.6755 dB`** | **`+0.2626 / +0.3661 dB`（CPU 超過！）** |
| SSIM All | `0.948362` | **`0.949285`** | **`+0.000923`（CPU 超過！）** |
| VMAF / 規格準拠 | `99.9397` | `99.5770` | `ffmpeg -v error -xerror = 0`（全 1,500f）、全 I/P 参照 0-pixel diff |
| 6点 BD-rate (CRF 17..32) | 基準 | **Y `-0.4268%` / SSIM `-1.3880%` / U `-7.1719%` / V `-10.1768%`** | **全 4 指標 CPU 超過！** 6点平均倍率 **`9.731x`**（CRF17 **`10.52x`**, **CRF20 `10.67x`**, CRF23 **`10.26x`**, CRF26 `9.77x`, CRF29 `9.02x`, CRF32 `8.14x`） |


---

## Wave 11 進捗（2026-12-02）：H.264 1080p 正式 3ペア Warm ABBA **`10.57x`**（保守 **`10.30x`** / ピーク **`10.87x`** / **6点平均 `10.08x` 突破** / **Cold Start `6.93x` (`1.648s`)**）＋ 6点 BD-rate さらに改善（**Y `-0.492%` / SSIM `-1.743%` / U `-7.584%` / V `-10.246%`**）

### 1. 追加採用した最適化（凍結先 `performance_lab/h264_goal8/frozen_h264_dpb_10_57x_20261202`）
1. **`RX_H264_SKIP_INTRA_INTER=105`**: `k_me_b_frame_wg32` で DC-SATD が Inter コストを明確に下回る MB に `0x82` フラグを付与し、`k_dct_quant_b_only` と `k_inter_reconstruction_cache_batch_wg32` の不要 Inter 変換・再構成をスキップ。
2. **`RX_H264_ME_FAST=1`**: `k_me_b_frame_wg32` の不要対角・重複 SATD チェックを省略。Wave 10 で CPU PL1 律速が解消されたことで、GPU 短縮分が壁時間へ直結。

### 2. 正式 3ペア Warm ABBA ＋ Cold Start ＋ 6点 BD-rate 結果（`formal_h264_1080p_20261202_141804/summary.json`）

| 指標 | CPU (`x264 medium` CRF 23) | GPU (Wave 11, CRF 22.950) | 差分 / 判定 |
|---|---:|---:|---|
| 正式 Warm ABBA 中央値（熱定常） | `11.4134s` | **`1.0799s`** (**`231.5 fps`**) | **`10.5690x`**（保守 **`10.3020x`** / ピーク **`10.8736x`**） |
| Cold Start 中央値（デーモンなし） | `11.4134s` | **`1.6481s`** (`min 1.6035s`) | **`6.9252x`**（Warm 6/6 + Cold 3/3 同一 SHA-256 `b5515912c5aee09b`） |
| 実ファイルサイズ | `25,981,369 B` | `25,994,160 B` | **`100.049%`**（`+0.049%`, `±0.5%` 厳密合格） |
| Y-PSNR / min-Y | `38.1396 / 37.5400 dB` | **`38.1971 / 37.9000 dB`** | **`+0.0576 dB` / `+0.3600 dB`（CPU 超過）** |
| U / V-PSNR | `41.7417 / 43.3094 dB` | **`42.0129 / 43.6773 dB`** | **`+0.2712 / +0.3679 dB`（CPU 超過）** |
| SSIM All | `0.948362` | **`0.949340`** | **`+0.000978`（CPU 超過）** |
| 6点 BD-rate (CRF 17..32) | 基準 | **Y `-0.4918%` / SSIM `-1.7431%` / U `-7.5844%` / V `-10.2458%`** | **全 4 指標 CPU 超過・6点平均 `10.083x`（10倍突破！）**（CRF17 `10.83x`, CRF20 `10.62x`, **CRF23 `11.01x`**, CRF26 `10.20x`, CRF29 `9.29x`, CRF32 `8.55x / 0.985s`） |


### 3. H.264 720p（`vidyo1_720p_300`）正式 3ペア Warm ABBA ＋ 6点 BD-rate 更新（`formal_h264_720p_20261202_142901/summary.json`）
- Wave 9〜11 のバッチ最適化群（`ME_FAST=1`, `ZERO_SKIP=1`, `DIRECT_DMA=1`, `ZERO_D2H_COPY=1`, `UNLOCKED_PIPE=1`, `CABAC_THREADS=6`, PGO+LTO）＋ `--subme 5 --ref 2 --rc-lookahead 16` を適用。

| 指標 | CPU (`x264 medium` CRF 23) | GPU (720p 更新版, CRF 21.359) | 差分 / 判定 |
|---|---:|---:|---|
| 正式 Warm ABBA 中央値 | `1.3292s` | **`0.9465s`** (**`317.0 fps`**) | **`1.4042x`**（ピーク `1.453x` / 保守 `1.176x`, 従来の `1.2985s` から `-352 ms` 短縮） |
| Cold Start 中央値 | `1.3292s` | `1.4987s` (`min 1.4903s`) | `0.887x`（Warm 6/6 + Cold 3/3 同一 SHA-256 `97ac7d8063a2ea4d`） |
| 実ファイルサイズ | `830,445 B` | `828,018 B` | **`99.708%`**（`-0.292%`, `±0.5%` 厳密合格） |
| Y-PSNR / min-Y | `42.5946 / 40.2500 dB` | `42.5773` / **`40.6800 dB`** | **`-0.0173 dB`（ほぼ同等）** / **`+0.4300 dB`（CPU 超過）** |
| SSIM All | `0.983492` | **`0.983769`** | **`+0.000277`（CPU 超過！）** |
| 6点 BD-rate (CRF 17..32) | 基準 | **Y `-0.1497%` / SSIM `-5.0394%`** | **Y-PSNR・SSIM ともに CPU 超過！** 全 1,800f `xerror=0`（注：`--subme 5` 起因の U/V `-0.46/-0.51 dB` は `--subme 6` で `+0.042/+0.006 dB` へ回復、`0.983s`） |


### 4. 別素材汎化検証（`bbb2160p60_segment_0184_0199` 1080p 250f, 低ビットレート CGI `3.98 Mbps`）
- 過学習チェックとして高動き実写（`riverbed 21 Mbps`）とは性質が正反対の低ビットレート CGI 映像（CPU `x264 medium`: `2.345s / 106.6 fps`, `2.07 MB`, `Y=43.3191 dB`, `SSIM=0.985459`）を計測：
  1. Wave 11 そのまま（`SKIP_INTRA_INTER=105`, `--scenecut 0`）: `0.845s (2.78x)`, `Y -4.73 dB` — 低ビットレート CGI の平坦 Inter MB を `SKIP_INTRA_INTER` が誤って Intra 強制することが原因と特定。
  2. `SKIP_INTRA_INTER=0`＋`--scenecut 40`＋`--rc-lookahead 16`（`P=1`）: `1.002s (2.34x)`, `Y -1.80 dB`（即座に `+2.93 dB` 回復）。
  3. `P=0 + DIRECT_EXACT=2 + --subme 5`（720p 構成）: `1.456s (1.61x)`, `Y -0.78 dB`。
- **対策実施**: `k_me_b_frame_wg32` の `SKIP_INTRA_INTER` 条件に `best_inter_rd > (uint)(satd_lam * 40)` の平坦ブロック安全ガードを追加（平坦 Inter MB を絶対に Intra 強制しない）。また低ビットレート素材で `P=1` が CPU 同等画質に届くためには、GPU ME への多参照・8×8 サブ分割・低残差 Trellis 量子化（または適応ルーティング）が構造的要件であることが明確化。
