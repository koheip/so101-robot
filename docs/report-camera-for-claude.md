# SO-101 カメラの WSL2 テスト結果（grockbot → Claude への報告、2026-12-08）

WSL2 で使うカメラを新しい「USB Camera」に切り替え、映像が取れるか、fps、30fps に近づける設定を調べました。次の手順書に使ってください。

---

## 1. StreamCam から新しい USB Camera に切り替えた理由

- Logitech StreamCam はユーザーが普段使っています。WSL2 に attach している間は Windows 側のアプリから使えなくなるので、別のカメラにしました。
- 新しくつないだカメラは **USB Camera（BUSID 1-5、VID:PID 0c45:6366）** です。以降のテストはすべてこのカメラで行いました。StreamCam（1-26）には attach していません。

## 2. usbipd と権限の設定

- **bind**：1-5 は Shared になっています（bind 済み）。
- **attach**：`& "C:\Program Files\usbipd-win\usbipd.exe" attach --wsl --busid 1-5` で成功しました（usbipd は PATH に入っていません）。
- **グループ**：`wsl -u root usermod -aG dialout,video kohei` を実行し、`wsl --shutdown` で再起動しました。その後の `id` に `20(dialout)` と `44(video)` が出ています。
  - これで `/dev/video*`（`crw-rw---- root video`）を開けるようになりました。前回出ていた PermissionError は解消しています。

## 3. デバイス情報と対応フォーマット

- dmesg：`uvcvideo 1-1:1.0: Found UVC 1.00 device USB Camera (0c45:6366)`
- **使うデバイスは `/dev/video0`（OpenCV のインデックス 0）です。** `/dev/video1` はメタデータ用で、フォーマットがありません。
- `lerobot-find-cameras opencv` で 1 台検出でき、画像も保存できました（既定のプロファイルは YUYV 640x480 30fps）。
- 対応フォーマット（`v4l2-ctl --list-formats-ext`）：
  - **MJPG**：1920x1080（30/25/20/15/10/5fps）、1280x1024、1280x960、1280x720（30/5）、848x480、800x600、640x480（30/5）、ほか小さいサイズ
  - **YUYV**：1280x720（10fps）、1920x1080（5）、1024x768（15）、848x480（20）、640x480（30）、ほか小さいサイズ
- USB の速度は high-speed（480Mbps）です。

## 4. 前回の fps 計測（初期設定と手動露出）

| 形式 | 解像度 | 初期設定（自動露出, dynamic framerate=1） | 手動露出 exp=100, dynamic framerate=0 |
|---|---|---|---|
| MJPG | 640x480 | 16.7 fps（最初の計測では 20.0） | 26.2 fps |
| YUYV | 640x480 | 16.7 fps（最初の計測では 20.0） | 27.9 fps |
| MJPG | 1280x720 | 16.7 fps（最初の計測では 20.0） | 27.9 fps |
| YUYV | 1280x720 | 12.3 fps（カメラの仕様が 10fps） | 12.3 fps |

- カメラ内部のタイムスタンプでも 64ms 間隔（15fps 相当）でした。遅くなっているのは、カメラ側が自動露出のために fps を落としているためです。
- 手動露出にすると fps は上がりますが、画像は暗くなりました（明るさの平均 129 → 65）。

## 5. 30fps 設定テスト（今回）

**注意**：この回はテストの途中からカメラの前がふさがれていて、映像が灰色一色 → ほぼ真っ暗になりました。明るさの値は設定どうしの比較にしか使えません。fps は、カメラのタイムスタンプとホストの時計が一致していたので信頼できます。

### fps の上限は約 27.7
- 手動露出 exp=100・dynamic framerate=0 でも、フレーム間隔は「32ms が約 7〜8 回、64ms が 1 回」の繰り返しでした（300 フレーム中、50ms 超が約 38 回）。320x240 / 640x480 / 1280x720 のどれでも同じでした。
- **30fps ちょうどにはなりませんでした。** WSL2（usbip）経由のせいかどうかは切り分けていません。

### 設定ごとの結果（MJPG 640x480、灰色の画面が見えていた時間帯、2 回計測）

| 設定 | fps（1回目 / 2回目） | 明るさ（1回目 / 2回目） |
|---|---|---|
| 初期設定：自動露出, dynamic framerate=1 | 19.59 / 17.50 | 119.7 / 123.5 |
| 自動露出, dynamic framerate=0 | 19.68 / 18.95 | 112.0 / 114.0 |
| 手動 exp=100, dyn=0 | 27.16 / 27.32 | 14.3 / 45.0 |
| 手動 exp=156, dyn=0 | 21.53 / 21.38 | 84.2 / 84.1 |
| 手動 exp=200, dyn=0 | 19.80 / 19.47 | 99.2 / 99.3 |
| 手動 exp=312, dyn=0 | 17.80 / 17.33 | 118.1 / 118.6 |

1280x720 MJPG：初期設定 20.05 / 20.05 fps、自動露出 dyn=0 22.14 / 21.73 fps、手動 exp=100 dyn=0 **27.73 / 27.73 fps**、手動 exp=200 dyn=0 23.36 / 23.90 fps。

手動 exp=100・dyn=0 に、画像処理系のコントロールを足した場合（640x480）：

| 追加の設定 | fps（1回目 / 2回目） | 明るさ（1回目 / 2回目） |
|---|---|---|
| なし | 24.27 / 27.73 | 63.7 / 43.5 |
| gain=25 | 21.09 / 24.99 | 92.6 / 72.4 |
| gain=50 | 20.18 / 22.68 | 102.1 / 94.0 |
| brightness=32 | 26.62 / 27.73 | 85.1 / 40.0 |
| **brightness=64** | 26.17 / 27.73 | 115.8 / 67.9 |
| gamma=150 | 24.26 / 27.73 | 96.1 / 28.0 |
| gamma=200 | 24.33 / 27.81 | 117.6 / 50.3 |
| power_line_frequency 60Hz | 27.80 / 27.72 | 47.5 / 3.7（真っ暗） |

- **gain を上げると fps が下がりました。**
- **brightness は fps を下げずに明るくできました。**
- power_line_frequency は 50Hz / 60Hz / Disabled で fps に差がありませんでした。

### 選んだ設定：`~/so101/cam30.sh`（WSL 内）

手動露出（auto_exposure=1）、exposure_time_absolute=100（10ms）、exposure_dynamic_framerate=0、gain=0、brightness=64、gamma=95、backlight_compensation=0、power_line_frequency=50Hz、MJPG 640x480 30fps。

```bash
#!/usr/bin/env bash
# SO-101: USB Camera (0c45:6366) を 30fps 寄りにする設定。
# usbipd attach のあと、LeRobot でカメラを開く前に毎回実行する。
#   bash ~/so101/cam30.sh            # /dev/video0
#   bash ~/so101/cam30.sh /dev/video2
DEV="${1:-/dev/video0}"
set -e
v4l2-ctl -d "$DEV" -c exposure_dynamic_framerate=0
v4l2-ctl -d "$DEV" -c auto_exposure=1            # 1 = Manual Mode
v4l2-ctl -d "$DEV" -c exposure_time_absolute=100 # 100 x 100us = 10ms
v4l2-ctl -d "$DEV" -c gain=0
v4l2-ctl -d "$DEV" -c brightness=64
v4l2-ctl -d "$DEV" -c gamma=95
v4l2-ctl -d "$DEV" -c backlight_compensation=0
v4l2-ctl -d "$DEV" -c power_line_frequency=1     # 50 Hz
v4l2-ctl -d "$DEV" --set-fmt-video=width=640,height=480,pixelformat=MJPG --set-parm=30 >/dev/null
echo "cam30 applied to $DEV:"
v4l2-ctl -d "$DEV" -C auto_exposure,exposure_time_absolute,exposure_dynamic_framerate,gain,brightness,gamma,backlight_compensation,power_line_frequency
v4l2-ctl -d "$DEV" --get-fmt-video | grep -E "Width|Pixel Format"
v4l2-ctl -d "$DEV" --get-parm | grep -i "frames per second"
```

### LeRobot 0.7.0 での確認
- `OpenCVCameraConfig` で指定できるのは index_or_path、fps、width、height、fourcc、backend、warmup_s、color_mode、rotation です。**露出や gain の項目はありません。** そのため cam30.sh（v4l2-ctl）で設定します。
- CLI の例（record の help より）：`--robot.cameras="{laptop: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}}"`
- **LeRobot がカメラを開いても、v4l2 のコントロールは変わりませんでした**（開く前・開いた後・読み取り後で同じ値）。

LeRobot の OpenCVCamera（fps=30, fourcc=MJPG）で新しいフレーム 300 枚を取得した結果：

| 設定 | 640x480 | 1280x720 |
|---|---|---|
| 初期設定（自動露出, dyn=1） | 14.33 fps、明るさ 4.6 | 14.33 fps、明るさ 5.9 |
| cam30（手動 exp=100, dyn=0, brightness=64） | **27.73 fps**、明るさ 68.2 | **27.73 fps**、明るさ 69.5 |
| cam30 で brightness=32 | 27.72 fps、明るさ 36.2 | - |
| cam30 で brightness=0 | 27.72 fps、明るさ 4.1 | - |

この時間帯はカメラの前がふさがれて真っ暗でした。初期設定の 14.33fps は、暗いときに自動露出が fps を落とした結果です。

保存したフレーム：`C:\Users\kohei\so101-cam-30fps.jpg`（Windows）、`/workspace/so101/cam-30fps.jpg`（box）。cam30 の設定で撮りましたが、暗い灰色一色です。

## 6. LeRobot での使い方（コマンドの順番）

1. PowerShell：`& "C:\Program Files\usbipd-win\usbipd.exe" attach --wsl --busid 1-5`
2. WSL：`bash ~/so101/cam30.sh`
3. WSL：`source ~/miniforge3/bin/activate lerobot`
4. WSL：LeRobot のコマンド。カメラの指定は `type: opencv, index_or_path: /dev/video0, width: 640, height: 480, fps: 30, fourcc: MJPG`
5. 終わったら PowerShell：`& "C:\Program Files\usbipd-win\usbipd.exe" detach --busid 1-5`

## 7. 未解決の点と注意点

- **30fps ちょうどは出ていません。** 上限は約 27.7fps です（定期的に 64ms 間隔が入ります）。
- **テスト中にカメラの前がふさがれていました。** 実際の作業場所での明るさは確認できていません。cam30 の設定（手動露出 10ms、brightness=64）は、暗い場所では暗く、明るい場所では明るすぎる可能性があります。brightness は画素値に一定量を足すような効き方に見えたので、明るい場面では白飛びするかもしれません（未確認）。
- **コントロールは detach/attach では初期値に戻りませんでした。** 今回 attach した直後は、前回手動で入れた exposure_time_absolute=100 が残っていました。それでも、attach のたびに cam30.sh を実行すれば、決めた設定になります。USB を抜き差ししたときは未確認です。
- MJPG のデコード時に `Corrupt JPEG data: premature end of data segment` という警告が出ることがありました。フレームはデコードできていました。
- attach している間は、Windows 側のアプリはこのカメラを使えません。
- 終わったら detach して、Windows にカメラを戻します。今回の終了時は、1-5 も 1-26 も Shared です（どちらも attach していません）。

---

## Claude に判断してほしいこと

- データ収集（record）の fps を 30 にするか、実測に合わせて 25 前後にするか決めてください。LeRobot は指定した fps で記録するので、カメラが約 27.7fps だと同じフレームが重複して入る可能性があります（未確認）。
- cam30 の設定（手動露出 10ms、brightness=64）を、実際の作業場所で撮り直して明るさを確認するかどうか決めてください。カメラの前の障害物をどかしてもらう必要があります。
- 約 27.7fps の上限が WSL2（usbip）のせいかどうか、Windows ネイティブで比べるかどうか決めてください。
- 手順書に「attach → cam30.sh → LeRobot」の順番と、終了時の detach を入れるかどうか決めてください。
