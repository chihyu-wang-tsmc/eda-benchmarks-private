# eda-benchmarks-private

**不公開的 repo，請勿改成公開或轉散布。**

這裡存放公開測資 repo 因授權或著作權而沒有收錄的第三方程式與文件，只供內部留存。公開的測資總索引在 [eda-benchmarks](https://github.com/chihyu-wang-tsmc/eda-benchmarks)。

所有檔案都從官方網站下載，內容沒有修改；每個子資料夾都附 `SHA256SUMS`。

## ISPD2014/

[ISPD 2014 比賽下載頁](https://www.ispd.cc/contests/14/web/downloads.html)上提供、但沒有放進公開 repo [ISPD2014_benchmarks](https://github.com/chihyu-wang-tsmc/ISPD2014_benchmarks) 的檔案。2026-12-04 下載，路徑和官方網站相同。

| 檔案 | 內容 | 大小（bytes） | 授權與備註 |
|---|---|---|---|
| `nctugr/nctugr.tar.gz` | NCTUgr 全域繞線器 C++ API：標頭檔、靜態函式庫 `Router.a`、範例 `main.cpp`、`Makefile`、說明文件 `README.pdf` | 1,000,179 | 官方下載頁註明只限學術研究團體使用；產業或商業用途必須先聯絡作者 Wen-Hao Liu（dnoldnol@gmail.com）另簽授權。編譯需要 gcc 4.6.1 以上 |
| `rippledp/rippledp.tgz` | RippleDP 詳細擺放器 C++ API（ISPD 2014 比賽版）：靜態函式庫 `rippledp.a`、`rippledp.h`、範例 `main.c`、`Makefile`、`README` | 168,876 | 版權屬香港中文大學 Department of Computer Science and Engineering（2014），聯絡人 William Wing-Kai Chow、Evangeline F.Y. Young。需要 Si2 的 LEF/DEF 5.7 parser（`libdef.a`、`liblef.a`） |
| `doc/lefdefref.pdf` | LEF/DEF 5.7（2009）參考手冊 | 2,151,069 | Cadence 的文件 |
| `bin/ispd2014_placement_checker` | DEF 擺放結果檢查程式，是 Perl 腳本（作者 David Chinnery） | 32,515 | 第一行的直譯器路徑是佔位字 `#!/path-to-perl/bin/perl`，請用 `perl ispd2014_placement_checker …` 執行 |

### 核對

```bash
git clone https://github.com/chihyu-wang-tsmc/eda-benchmarks-private   # 需要這個私人 repo 的存取權限
cd eda-benchmarks-private/ISPD2014
sha256sum -c SHA256SUMS
tar -xzf nctugr/nctugr.tar.gz -C nctugr      # 解出「NCTUgr API/」資料夾
tar -xzf rippledp/rippledp.tgz -C rippledp
```

## ISPD2015/

[ISPD 2015 比賽下載頁](https://www.ispd.cc/contests/15/web/downloads.html)上提供、但沒有放進公開 repo [ISPD2015_benchmarks](https://github.com/chihyu-wang-tsmc/ISPD2015_benchmarks) 的檔案。2026-12-04 下載，路徑和官方網站相同。

| 檔案 | 內容 | 大小（bytes） | 授權與備註 |
|---|---|---|---|
| `nctugr/nctugr.tar.gz` | NCTUgr 全域繞線器 C++ API | 1,000,179 | 和 `ISPD2014/nctugr/nctugr.tar.gz` 逐位元相同。授權限制同上：只限學術研究團體使用，產業或商業用途必須先聯絡作者 Wen-Hao Liu（dnoldnol@gmail.com）另簽授權 |
| `rippledp/rippledp.tgz` | RippleDP 詳細擺放器 C++ API（ISPD 2015 比賽版）：`rippledp.a`、`rippledp.h`、範例 `main.c`、`Makefile`、`README` | 179,247 | 版權屬香港中文大學 Department of Computer Science and Engineering（2015），由 Evangeline F.Y. Young 教授與博士生 William Chow 提供。壓縮檔是在 macOS 上打包的，解開後會多出 `._*` 開頭的附屬檔，可以忽略 |
| `bin/placement_checker` | DEF 擺放結果檢查程式（ISPD 2015 版，Perl 腳本，作者 David Chinnery），和 2014 版有 43 行差異 | 33,163 | 第一行的直譯器路徑是原作者環境的路徑，請用 `perl placement_checker …` 執行 |

2015 下載頁上的 LEF/DEF 手冊只連到 Si2 網站，沒有提供檔案；官方說明它是同一份 2009 年版 LEF/DEF 5.7 參考手冊，已收在 `ISPD2014/doc/lefdefref.pdf`。

```bash
cd eda-benchmarks-private/ISPD2015
sha256sum -c SHA256SUMS
```

## ISPD2018/ 與 ISPD2019/

ISPD 2018／2019 Initial Detailed Routing Contest 的官方評分工具包。測資本身在公開 repo [eda-benchmarks](https://github.com/chihyu-wang-tsmc/eda-benchmarks) 的 `ISPD2018/`、`ISPD2019/`。2026-12-05 從官方網站下載，內容沒有修改。

| 檔案 | 內容 | 大小（bytes） |
|---|---|---|
| `ISPD2018/ispd18eval.tgz` | 評分程式 `ispd18eval`（Linux 執行檔）、`ispd18eval.sh`、給 Innovus 用的 `ispd18eval.tcl`、權重檔 `ispd18eval.w`、`README` | 1,013,063 |
| `ISPD2019/ispd19eval.tgz` | 同上，2019 版（`ispd19eval` 執行檔、`.sh`、`.tcl`、`.w`、`README`） | 3,302,889 |

兩包都要先裝好 Cadence Innovus，並把它加進 `PATH` 才能用。兩年的下載頁也都有 LEF/DEF 參考手冊，和 `ISPD2014/doc/lefdefref.pdf` 逐位元相同（SHA-256 一致），所以沒有重複收錄。

```bash
cd eda-benchmarks-private/ISPD2018 && sha256sum -c SHA256SUMS
cd ../ISPD2019 && sha256sum -c SHA256SUMS
```

## ISPD2010_CNS/

ISPD 2010 High Performance Clock Network Synthesis Contest 的評分腳本與 starter package。測資本身在公開 repo [eda-benchmarks](https://github.com/chihyu-wang-tsmc/eda-benchmarks) 的 `ISPD2010_CNS/`。2026-12-07 從[官方網站](https://www.ispd.cc/contests/10/ispd10cns.html)下載，內容沒有修改，路徑和官方網站或官方壓縮檔相同。

| 檔案 | 內容 | 大小（bytes） | 授權與備註 |
|---|---|---|---|
| `final_results/eval2010v07.pl` | 評分腳本最終版（2010 年 3 月，Perl），從官方 `final_results.tar.gz` 解出 | 37,916 | 官方網頁沒有寫授權條款。執行需要 ngspice 和下面的模型卡 |
| `starter_package.zip` | 官方 starter package：舊版評分腳本 `eval2010.pl`、模型卡 `tuned_45nm_HP.pm`、兩個 inverter subckt、格式說明、範例輸入與輸出、`notes.txt` | 13,381 | 模型卡是官方調整過的 PTM 45nm HP，源自 Arizona State University 的 PTM |

```bash
cd eda-benchmarks-private/ISPD2010_CNS
sha256sum -c SHA256SUMS
unzip starter_package.zip
```

## 新增檔案的規則

- 每個來源一個子資料夾（例如 `ICCAD2015/`），保留官方網站上的相對路徑。
- 子資料夾附 `SHA256SUMS`，並在這份 README 加一節，寫清楚來源網址、下載日期、每個檔案的授權限制。
- 單檔超過 49 MiB 時切成 49 MiB 分割檔，做法和公開 repo 相同。
