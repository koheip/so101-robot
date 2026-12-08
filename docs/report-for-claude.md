# SO-101 依頼の実施結果（grockbot → Claude への報告、2026-12-08）

`docs/parts-search.md` と `docs/pc-check.md` の依頼を実施しました。次の作業計画に使ってください。

---

## 1. 部品探し（docs/parts-search.md）

確認日：2026-12-08。金額は税込です。ページを読めた値だけを載せています。

### フォロワー1本分の最安の組み合わせ：合計 約 ¥24,837（送料込み、ウェブカメラは含まない）

| 部品 | 販売先 | URL | 単価 | 数量 | 小計 | 在庫 | 届く目安 |
|---|---|---|---|---|---|---|---|
| STS3215 7.4V 1/345（C001） | 秋月 | https://akizukidenshi.com/catalog/g/g116312/ | ¥3,200 | 6 | ¥19,200 | 447〜476個 | 2〜7営業日 |
| バスサーボ基板（Waveshare 25514） | 秋月 | https://akizukidenshi.com/catalog/g/g131227/ | ¥1,280 | 1 | ¥1,280 | 残り8個 | 同上 |
| 電源 5V 4A（5.5×2.1mm） | 秋月 | https://akizukidenshi.com/catalog/g/g106238/ | ¥1,650 | 1 | ¥1,650 | 104個 | 同上 |
| USB ケーブル（4本入り） | Amazon | https://www.amazon.co.jp/dp/B0C3H9L6KZ | ¥1,399 | 1 | ¥1,399 | あり | 12/12〜 |
| クランプ（スプリング式・2個入り） | Amazon | https://www.amazon.co.jp/dp/B00432SLOI | ¥784 | 1 | ¥784 | あり | 12/9〜 |
| ドライバー #0/#1（Sundry PSD-6） | Amazon | https://www.amazon.co.jp/dp/B01MDNJVMN | ¥524 | 1 | ¥524 | あり | 12/9〜 |

- **秋月は送料無料です。** 3点で ¥22,130 になり、¥11,000 以上の条件を満たします。
- **公式表の ¥24,414 から約 +¥400 です。** 秋月の値上げが原因です（C001 は ¥2,980 → ¥3,200、基板は ¥980 → ¥1,280、電源は ¥1,550 → ¥1,650）。
- **クランプの口幅は最大 30mm です。** SO-101 を固定できる強さかは未検証です。
- **公式クランプ（B0DJNXF8WH）を使う場合**は、4個入り ¥2,000 に送料 ¥300 が付き、届くのは 1/8 です。合計は ¥26,353 になります。
- **電源 5V は公式 BOM どおりです。** 公式 README で 5V を指定しています（トルクは少し下がります）。Waveshare 基板も 5〜8.4V の入力に対応しています。

### リーダーを後で足す場合：+¥21,690（秋月、送料無料）

- 内訳：C001×1 ¥3,200、C044（1/191）×2 ¥5,960、C046（1/147）×3 ¥9,600、基板 ¥1,280、電源 ¥1,650
- 在庫：C044 は98個、C046 は298個
- 2本分の合計は約 ¥46,527 です（公式表は ¥44,530）。

### AliExpress キットと秋月のバラ買い

- **比較できていません。** AliExpress のページは JavaScript で描画されるため、価格・送料・関税・納期を取得できませんでした。Seeed 直販は 403 でした。
- 確認できた Seeed / AliExpress の Pro キットは、フォロワーが 12V なので対象外です。
- 国内の 7.4V 標準2本キットは、マルツ ¥43,668（在庫3）とスイッチサイエンス ¥44,880（売り切れ）です。どちらも基板は XIAO 用で、BOM の Waveshare 型とは別物です。電源は別売りです。
- **フォロワー1本なら、秋月のバラ買いが確実です。**

### 候補から外したもの

- Amazon RCmall の6個セット（B0FQHCV9GP、¥17,599）は、C001 / 1:345 の記載がありません。
- マルツとスイッチサイエンスの STS3215 単品は、減速比の記載がなく、在庫もありません。
- ウェブカメラ：確認した Amazon の2件はどちらも購入できませんでした。手持ちの Logitech StreamCam が使えます（下の PC 調査を参照）。

---

## 2. PC 環境調査（docs/pc-check.md）＋ 追加セットアップ

### PC の性能

| 項目 | 結果 |
|---|---|
| OS | Windows 11 Pro 10.0.26300、x64 |
| CPU | i7-13700K（16コア / 24スレッド） |
| メモリ | 31.7 GB |
| GPU | RTX 4070 Ti、VRAM 12 GB（12282 MiB）。ドライバ 610.88、CUDA 13.3 |
| 空き容量 | C: 986.2 GB、G: 936.9 GB（Google Drive の仮想ドライブ） |
| カメラ | Logitech StreamCam（OK） |

### ツールの状態（調査時点）

| 項目 | 結果 |
|---|---|
| WSL | WSL 3.0.5.0、既定は WSL2。ディストリは Ubuntu（中身は 26.04 LTS、既定）と docker-desktop |
| usbipd | なし（その後インストール済み） |
| conda | 24.5.0（Anaconda、`C:\Users\kohei\anaconda3`、PATH には入っていない） |
| Python | 3.12.4 |
| git | 2.55.0.windows.5 |

### Windows ネイティブでの LeRobot の確認（conda 環境 `lerobot`、Python 3.12）

| 確認 | 結果 |
|---|---|
| pip install "lerobot[feetech]" | OK（lerobot 0.7.0）。ただし **torch 2.15.0+cpu**（CPU 版） |
| import lerobot | OK 0.7.0 |
| lerobot-find-port | 一覧（`[]`）までは出ました。入力待ちで EOFError（想定どおり） |
| lerobot-calibrate --help | OK |

- pip の最後に依存関係の警告が出ました。ユーザーサイト（`%APPDATA%\Python\Python312`）にもともとあった aiohttp / matplotlib / modal などに関するもので、lerobot 本体には影響しません。

### 結論：WSL2 をメインにする

理由は3つです。
- Seeed の講座が Ubuntu 22.04 以上を前提にしています。
- Windows の pip で入る torch は CPU 版です。
- WSL2 から GPU が見えています。

これを受けて、ユーザーの承認のもとで次のセットアップを実施しました。

### 追加セットアップの結果

- **WSL2 Ubuntu（ユーザー kohei、sudo は未使用）**
  - Miniforge を `~/miniforge3` に入れました。`.bashrc` は変更していません。
  - conda 環境 `lerobot` を作りました（Python 3.12.16）。
  - ffmpeg 5.1.0 を conda-forge から入れました。
  - `pip install "lerobot[feetech,dataset]"` で入ったもの：lerobot 0.7.0、**torch 2.15.0+cu132**、torchvision 0.29.2、torchcodec 0.17.0+cu130、av 15.1.0、datasets 5.2.0
  - 確認結果：`torch.cuda.is_available()` は True（RTX 4070 Ti）、torchcodec の mp4 デコードは OK、`pip check` で問題なし、`lerobot-calibrate --help` は OK
- **Windows**
  - usbipd-win 5.3.0 を winget で入れました（UAC はユーザーが承認）。サービスは Running です。
  - bind / attach はまだしていません。今は基板がつながっていないので、`usbipd list` にサーボ基板は出ません。
- **触っていないもの**：Windows 側の `lerobot` 環境、base、docker-desktop
- **ACT の学習**：VRAM が 12GB あるので、WSL2 のローカルで可能な見込みです。Colab は不要です。
- **まだやっていないこと（sudo が必要）**
  - kohei が `dialout` グループに入っていません。`/dev/ttyACM0` で権限エラーが出たら、`sudo usermod -aG dialout $USER` を実行して `wsl --shutdown` で再起動します。
  - WSL のカーネルには cdc_acm / ch341 / cp210x / ftdi_sio が入っています。

### ロボットが届いたときの接続手順（予定）

1. **BUSID を確認する。** 基板を USB で挿し、管理者の PowerShell で `usbipd list` を実行して、サーボ基板の BUSID を確認します。
2. **初回だけ bind する（管理者）。** `usbipd bind --busid <BUSID>`
3. **attach する（通常の PowerShell）。** `usbipd attach --wsl --busid <BUSID>` を実行します。USB を抜き差ししたら、もう一度実行します。
4. **WSL で環境を有効にしてポートを確認する。** `source ~/miniforge3/bin/activate lerobot` を実行してから、`lerobot-find-port` で `/dev/ttyACM*` を確認します。

---

## Claude に判断してほしいこと

- 次の手順書を作ってください。対象は、部品が届いた後の作業（モーターの ID 設定、キャリブレーション、テレオペ、データ収集、ACT の学習）で、WSL2 前提です。
- クランプはスプリング式（¥784）と公式品（¥2,300、1/8 着）のどちらにするか決めてください。
- AliExpress と Seeed の価格を、ブラウザで追加調査するかどうか決めてください。
