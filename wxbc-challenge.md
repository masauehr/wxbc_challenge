# WXBCチャレンジ（気象庁GPVデータ分析チャレンジ）

気象ビジネス推進コンソーシアム（WXBC）の講習シリーズ。プロジェクトは `~/projects/wxbc_challenge`（GitHub public: masauehr/wxbc_challenge）。
テーマが増えるたびに `challenge_YYYYMMDD/` を追加する。案内ページは `https://www.wxbc.jp/challenge_YYYYMMDD/`。

## テーマ一覧

| フォルダ | 開催日 | テーマ | 状態 |
|---|---|---|---|
| `challenge_20261222` | 2026-12-22 | 面的気象統計データ利用編 | 環境構築完了・当日待ち |

## 共通: Mac での wgrib2 コンパイル手順

主催者の事前準備ガイド（SetupGuide4-2.pdf）の「コンパイルしてインストール」節は Ubuntu 向け。Mac では次のように読み替える。
面的気象統計（JMA）のテーブルを組み込んだ wgrib2 が必要で、以前から持っている wgrib2 は使えない。

### Ubuntu の手順との対応

| ガイド（Ubuntu） | Mac |
|---|---|
| `sudo apt install libnetcdf-dev` | `brew install netcdf` |
| git / CMake / gcc | 導入済みならそのまま（`cmake --version` が3.15以上） |
| 「デスクトップ」で作業 | `~/WXBC` の中で作業（`~/projects` 配下は避ける。ソースが大きいため） |

### 注意（過去の事故の再発防止）

- **conda 環境は無効にして実施する**（wx311 などを `conda deactivate`）。conda のコンパイラ・ライブラリを拾うとビルドが混乱する。
- brew の一括更新で python が切り替わる事故があったため、更新の連鎖を止めて実行する。

```bash
HOMEBREW_NO_AUTO_UPDATE=1 HOMEBREW_NO_INSTALL_UPGRADE=1 brew install netcdf
```

  実績: netcdf 4.10.1 を導入。依存の hdf5 の要求で zstd が 1.6.0 に上がったほかは更新なし。python3 は 3.14.10 のまま。

### 手順

```bash
cd ~/WXBC
git clone "https://github.com/NOAA-EMC/wgrib2"     # 2026-12-03 版 (FT2026-2) を取得
cd wgrib2
```

1. 面的気象統計の情報ファイル `JMA_gribtable.dat`（講義資料 challenge4-2 に同梱）を `src/gribtables/jma/` に置く（`jma` フォルダは新規作成）。
2. `src/gribtab.c` の85行目付近の `#include` の並びに次を追記する（実績: 87行目）。

   ```c
   #include "gribtables/jma/JMA_gribtable.dat"
   ```

3. `CMakeLists.txt` を変更する。

   ```diff
   -option(USE_NETCDF "Use NetCDF" off)
   +option(USE_NETCDF "Use NetCDF" on)
   -option(USE_G2CLIB "Use with g2clib? (Enables g2c decoders.)" ON)
   +option(USE_G2CLIB "Use with g2clib? (Enables g2c decoders.)" OFF)
   ```

4. ビルドして install する。

   ```bash
   mkdir build && cd build
   cmake .. -DCMAKE_BUILD_TYPE=Release
   make -j8
   make install     # build/install/bin/wgrib2 ができる
   ```

   cmake の出力で NetCDF が見つかっていること（`/opt/homebrew/lib/libnetcdf.dylib`）を確認する。

### 配置（ガイドの (5)(6) の読み替え）

ガイドは `~/WXBC/wgrib2/` に実行ファイルだけを置く。クローンしたソースと名前が衝突するため、ソースを別名にした。

```bash
cd ~/WXBC
mv wgrib2 wgrib2_src                    # ソース（ビルド済み）を退避。削除せず残す
mkdir wgrib2
cp wgrib2_src/build/install/bin/wgrib2 wgrib2/wgrib2
./wgrib2/wgrib2 -version                # 3.8.0
```

| 内容 | 場所 |
|---|---|
| 実行ファイル | `~/WXBC/wgrib2/wgrib2` |
| ソース・ビルド | `~/WXBC/wgrib2_src` |
| 講義資料 | `~/WXBC/challenge4-2` |
| GPVデータ | `~/WXBC/jmadata` |

### 落とし穴

- この wgrib2 は brew の netcdf（`libnetcdf.22.dylib`）を動的リンクする。**`brew uninstall netcdf` や netcdf のバージョンが上がる更新をすると起動しなくなる**。その場合は `wgrib2_src/build` で `make && make install` をやり直し、再度コピーする。
- ガイドの Jupyter Lab 起動（Anaconda Prompt）は Windows 向け。Mac は `conda activate wx311` → `jupyter lab`。`conda wx311` と打つとエラーになる（`activate` が必要）。
- ガイドのダウンロード元（wxbc.jp）の配布物は再配布しない。リポジトリには入れず `.gitignore` で除外する。
- ガイドの (6) 後始末はデスクトップの作業フォルダの削除だが、今回はソースを `wgrib2_src` に残している（再ビルドに必要）。

### 注意: Google Colab で受講する場合（libnetcdf-dev が必要）

Colab 用の事前準備ガイド（SetupColab_Guide4-2.pdf）と `SetupColab4-2.ipynb` には、**NetCDF ライブラリの導入手順がない**。
`libnetcdf-dev` を `apt` で入れる指示は、Windows 以外向けの `SetupGuide4-2.pdf`（8ページ「(1) 開発ツールのインストール」の `sudo apt install libnetcdf-dev`）にだけある。

- **症状:** ガイドどおりにコンパイルすると、wgrib2 の実行時に `libnetcdf.so.19` が見つからないエラーになる。
- **原因:** wgrib2 は NetCDF を動的リンクする（`-DUSE_NETCDF=ON`）。Colab（Ubuntu）の標準イメージにはシステムの libnetcdf が入っていない。`pip install netcdf4` は Python 側のパッケージで、別物のため解決しない。
- **対処:** ビルド前に次を実行する。

  ```python
  !apt-get install -y libnetcdf-dev
  ```

- ランタイムを新しくするたびにシステムのライブラリは消える。**wgrib2 の実行ファイルは Drive に残るが、`libnetcdf-dev` は毎回入れ直す**（`google.colab` の再実行セルと一緒に実行する）。
- Mac のローカルでは、同じ役割を `brew install netcdf` が果たす（上の「落とし穴」と同じ依存）。

### 動作確認

講義資料のテスト用データで wgrib2 が動作することを確認済み（2026-12-15）。

## challenge_20261222 — 面的気象統計データ利用編

- 案内: <https://www.wxbc.jp/challenge_20261222/>
- 2026-12-22（火）13:00〜16:00、オンライン（Zoom）。主催: WXBC、共催: 気象庁。
- 内容: 面的気象統計データ（推計気象分布・解析雨量などの面的実況値の統計）の読み込み、精度、産業データとの比較。
- 参加条件: 録画の公開に同意／Python経験者／受講環境を自分で構築できる。
- 使うデータ: jmadata.zip（約450MB）。取り出しは上記の wgrib2。
- 予習: 10月8日「入門」の 6.6「面的気象統計」。講義資料は仮版で、後日差し替え予定と案内あり。
- Python環境: conda `wx311`（numpy・scipy・matplotlib・netCDF4・pyproj・xarray・cartopy・pandas・scikit-learn・lightgbm が揃う。[python-venv](../pc-tips/python-venv.md) 参照）。

## 履歴

- 2026-12-15 プロジェクト作成。Mac での wgrib2 コンパイル・配置・動作確認まで完了。
- 2026-12-23 Google Colab で受講する場合の注意（`libnetcdf-dev` を `apt-get` で入れる必要あり。Colab 用ガイドに記載なし）を追記。
