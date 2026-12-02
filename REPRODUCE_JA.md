# 再現と作業再開

## 配置

sources-20261202.zipを展開するとsrc/h264、src/h264_tables、src/hevc_gpu、src/x265/sourceとexperimentsが得られます。evidenceアーカイブは元のperformance_lab以下の相対配置と凍結版のソース断片・manifestを保存しています。

現行スクリプトはD:/yuya/ssd/ucrt64/rx6500xt-multi-angle-lab等のWindows絶対パスを使用します。別環境ではROOT、BUILD、SRC、PATH、表ファイルのincludeパスを実配置に合わせて修正してください。アーカイブは現状の実装と履歴を復元するスナップショットです。

## ツールとビルド

MSYS2 UCRT64のGCC/G++、make、NASM、OpenCLヘッダーとAMD OpenCLランタイム、Python 3のnumpy/scipy、ffmpeg/ffprobeを使用しています。VMAF測定にはlibvmafを含むffmpegが必要です。

H.264のconfigureとMakefileはsrc/h264にあります。既存のconfig.makは元の環境の設定なので、移設先でconfigureを実行します。デーモンはRX_GPU_DAEMON_SERVERを定義し、OpenCLとOpenMPをリンクします。PGO/LTOビルドに使用した学習・ベンチマーク用スクリプトもexperimentsにあります。PGO収集バイナリや測定途中の出力を、凍結版と取り違えないようSHAを照合してください。

## 実測構成

h264_wave11_summary.jsonとh264_wave12_summary.jsonのgpu_flagsが各測定の設定です。H.264 1080pの主なCLI設定はmedium、aq-strength 0.6、bframes 3、b-adapt 0、scenecut 0、b-pyramid none、weightp 0、rc-lookahead 4です。CPUはmedium CRF23です。GPU CRFは各summaryのgpu_crfを使います。threadsやバッチサイズは履歴中で変更されているため、対象時点のスクリプトと凍結版を照合してください。

run_formal_h264_1080p_abba_rd6.pyとrun_formal_h264_720p_abba_rd6.pyを実配置へ合わせて、ビルドや別エンコードを重ねずに実行します。6点はCRF17/20/23/26/29/32です。

## 素材

riverbed_1080p25.y4mの250フレーム、vidyo1_720p_300.y4mの300フレームを使用しています。別素材のBBB 1080pも汎化試験に使用しています。動画の配布権をこの記録から推定せず、各素材の入手元と利用条件を確認して用意してください。
