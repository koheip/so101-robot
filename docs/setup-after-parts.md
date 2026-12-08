# 部品が届いた後の手順書（WSL2 前提）

作成日：2026-12-08、カメラ調査を反映して更新（LeRobot 0.7.0 / WSL2 Ubuntu / RTX 4070 Ti）
元にした公式ドキュメント：
- SO-101 のセットアップ：https://huggingface.co/docs/lerobot/so101
- 学習までの手順：https://huggingface.co/docs/lerobot/il_robots
- 講座（Seeed 日本語版）7章：https://wiki.seeedstudio.com/ja/robotics/soarm_sim2real_vla_chapter_7/

LeRobot は更新が速いので、コマンドがエラーになったら上の公式ページで最新の書き方を確認してください。

---

## 決めたこと

| 項目 | 決定 | 理由 |
|---|---|---|
| 作業する場所 | WSL2 の Ubuntu（conda 環境 `lerobot`） | 講座が Ubuntu 前提。WSL2 なら GPU 版の torch が動く |
| 最初に買うもの | フォロワー1本分（秋月のバラ買い、約 ¥24,000） | 予算。リーダーは後で +¥21,690 |
| クランプ | **ネジ式の C 型／F 型クランプ 2 個**（ホームセンターか 100 円ショップ） | スプリング式は、アームが速く動いたときにずれる恐れがある。公式品は届くのが 1/8 で遅い |
| AliExpress / Seeed の追加調査 | **しない** | フォロワー1本なら秋月が確実。見つかったキットは 12V 版や XIAO 基板で、今回の構成と違う |
| カメラ | **USB Camera（0c45:6366、BUSID 1-5）を WSL2 で使う**。`/dev/video0`、MJPG 640x480 | StreamCam は普段使いなので残す。WSL2 で映像が取れることは確認済み |
| 記録の fps | **30**（カメラの実測は約 27.7） | 公式の例や NVIDIA の参照データと同じ 30 にそろえる。足りない分は時々同じフレームが入るだけで、ACT の学習にはほぼ影響しない。最初の 5 回で動画を見て確認する |
| カメラの露出 | **自動ではなく手動で固定**（cam30.sh） | 模倣学習では、毎回同じ明るさの画像になる方が学習が安定する。自動露出だと暗いときに fps も落ちる |
| Windows ネイティブとの fps 比較 | **しない** | 27.7fps で十分。困ったときだけ調べる |
| 学習 | WSL2 のローカル GPU（VRAM 12GB） | ACT なら足りる見込み。Colab は不要 |

### クランプを買う前に

机の天板の厚さを測ってください。**天板の厚さ ＋ アームの台座の厚さ（数 mm）** より口が広いクランプを選びます。スプリング式（口幅 30mm）は厚い机だと入らないことがあります。

---

## 確認済みのこと（2026-12-08、grockbot の調査）

- WSL2 のカーネルにカメラ用ドライバ（uvcvideo）があり、USB Camera の映像が取れる
- WSL2 のユーザー kohei は `dialout`（シリアルポート）と `video`（カメラ）のグループに追加済み
- カメラ設定スクリプト `~/so101/cam30.sh`（WSL2 内）を作成済み。手動露出 10ms、brightness=64、MJPG 640x480 30fps
- LeRobot でカメラを開いても、cam30.sh の設定は変わらない

## 作業場所での明るさ調整（作業環境を作ったら一度だけ）

cam30.sh の設定は、カメラの前がふさがれた状態で決めたものです。計画表 No.15 で作業環境（ライトボックスなど）を作ったら、**実際の照明の下で一度撮り直して**、明るさを決め直します。

```bash
bash ~/so101/cam30.sh
lerobot-find-cameras opencv
```

保存された画像を見て、

- 暗い → `exposure_time_absolute` を 100 → 156 → 200 と上げる（上げるほど fps は下がる。20fps を下回らない範囲で）
- 白っぽい・白飛びする → `brightness` を 64 → 32 → 0 と下げる
- gain は上げない（fps が下がる）

決まった値を cam30.sh に書き戻し、以後は変えません。照明も毎回同じにします。

---

## 毎回の準備：基板とカメラを WSL2 につなぐ

usbipd は PATH に入っていないので、フルパスで実行します。PowerShell で毎回使うなら、先に次の 1 行を実行しておくと短く書けます。

```powershell
Set-Alias usbipd "C:\Program Files\usbipd-win\usbipd.exe"
```

1. サーボ基板に電源（5V）と USB を挿す
2. **管理者の PowerShell** で BUSID を確認する

   ```powershell
   usbipd list
   ```

   カメラ（USB Camera）は **1-5** です。サーボ基板の BUSID はつないでから確認します。

3. **初回だけ** サーボ基板を bind する（管理者の PowerShell。カメラは bind 済み）

   ```powershell
   usbipd bind --busid <基板のBUSID>
   ```

4. attach する（普通の PowerShell。USB を抜き差ししたら毎回やる）

   ```powershell
   usbipd attach --wsl --busid <基板のBUSID>
   usbipd attach --wsl --busid 1-5
   ```

5. WSL2 の Ubuntu で、カメラの設定をしてから環境を有効にする（**順番を守る**）

   ```bash
   bash ~/so101/cam30.sh
   source ~/miniforge3/bin/activate lerobot
   ```

6. 作業が終わったら、PowerShell でカメラと基板を Windows に戻す

   ```powershell
   usbipd detach --busid 1-5
   usbipd detach --busid <基板のBUSID>
   ```

カメラを使わない STEP（2〜7）では、カメラの attach と cam30.sh は飛ばしてかまいません。

---

## STEP 1：ポートを確認する

```bash
lerobot-find-port
```

「USB を抜いてください」と言われたら、**Windows 側で** `usbipd detach --busid <BUSID>` を実行し（またはケーブルを抜き）、Enter を押します。そのとき消えたポートがこの基板のポートです。たいてい `/dev/ttyACM0` です。

権限エラー（Permission denied）が出たら、WSL2 で `id` を実行して `dialout` が入っているか確認します（追加済みのはずです）。

---

## STEP 2：フォロワーのモーター ID を設定する（組み立てる前に）

```bash
lerobot-setup-motors \
    --robot.type=so101_follower \
    --robot.port=/dev/ttyACM0
```

- 画面の指示どおり、**言われたモーターだけを 1 個ずつ**基板につなぎ、配線を確認してから Enter
- グリッパー（ID 6）から始まって、根元の回転（ID 1）まで順に設定されます
- 設定が終わったモーターには、マスキングテープで ID を書いて貼る
- Waveshare の基板は、ジャンパー 2 つを **B（USB）側**にする

---

## STEP 3：フォロワーを組み立てる

講座 7 章を見ながら組み立てます。途中で写真を撮っておくと、配線を間違えたときに戻れて、README の制作記録にもなります。

---

## STEP 4：フォロワーのキャリブレーション

```bash
lerobot-calibrate \
    --robot.type=so101_follower \
    --robot.port=/dev/ttyACM0 \
    --robot.id=koheip_follower
```

- 全関節を可動範囲の**真ん中**にして Enter → 各関節を**端から端まで**ゆっくり動かす
- `--robot.id` は以後すべてのコマンドで **`koheip_follower`** にそろえる

---

## STEP 5：フォロワー単体で値が読めるか確認する

リーダーが届くまでの確認です。関節を手で動かしたとき、数字が変わればOKです。アームを動かす命令は送らない（読むだけ）ので安全です。

```bash
python - <<'EOF'
import time
from lerobot.robots.so101_follower import SO101Follower, SO101FollowerConfig

robot = SO101Follower(SO101FollowerConfig(port="/dev/ttyACM0", id="koheip_follower"))
robot.connect(calibrate=False)
try:
    for _ in range(20):
        obs = robot.get_observation()
        print({k: round(v, 1) for k, v in obs.items() if k.endswith(".pos")})
        time.sleep(0.5)
finally:
    robot.disconnect()
EOF
```

`import` でエラーが出たら、LeRobot の版で場所が変わった可能性があります。SO-101 の公式ページの「API」の例を確認してください。

**★ ここまでで「自作したフォロワーが PC とつながった」状態です。**

---

## STEP 6：リーダーを足す（リーダーの部品が届いたら）

リーダー用の基板にも usbipd で同じように bind / attach します。2 枚つなぐと `/dev/ttyACM0` と `/dev/ttyACM1` になります。どちらがどちらかは STEP 1 の方法で確認します（以下、リーダーを `/dev/ttyACM1` とします）。

```bash
# モーター ID（組み立てる前に）
lerobot-setup-motors \
    --teleop.type=so101_leader \
    --teleop.port=/dev/ttyACM1

# 組み立てた後にキャリブレーション
lerobot-calibrate \
    --teleop.type=so101_leader \
    --teleop.port=/dev/ttyACM1 \
    --teleop.id=koheip_leader
```

リーダーのサーボは**ギア比が 3 種類混ざります**（C001×1、C044×2、C046×3）。講座 7 章でどの関節にどれを使うか確認してから ID を設定してください。

---

## STEP 7：遠隔操作（テレオペ）

```bash
lerobot-teleoperate \
    --robot.type=so101_follower \
    --robot.port=/dev/ttyACM0 \
    --robot.id=koheip_follower \
    --teleop.type=so101_leader \
    --teleop.port=/dev/ttyACM1 \
    --teleop.id=koheip_leader
```

**★ ゴール1：リーダーを動かすとフォロワーが追従する。**

---

## STEP 8：カメラをつなぐ

「毎回の準備」でカメラ（1-5）を attach し、`bash ~/so101/cam30.sh` を実行してから、カメラが見えるか確認します。

```bash
lerobot-find-cameras opencv
```

カメラ付きで遠隔操作して、映像が出るか確認します。

```bash
lerobot-teleoperate \
    --robot.type=so101_follower \
    --robot.port=/dev/ttyACM0 \
    --robot.id=koheip_follower \
    --robot.cameras="{ top: {type: opencv, index_or_path: /dev/video0, width: 640, height: 480, fps: 30, fourcc: MJPG}}" \
    --teleop.type=so101_leader \
    --teleop.port=/dev/ttyACM1 \
    --teleop.id=koheip_leader \
    --display_data=true
```

---

## STEP 9：お手本を記録する

最初に一度だけ Hugging Face にログインします。

```bash
hf auth login
```

まず 5 回で流れを確認し、うまくいったら `num_episodes` を 50 にして本番を記録します（`YOUR_HF_NAME` は自分の Hugging Face のユーザー名）。

```bash
lerobot-record \
    --robot.type=so101_follower \
    --robot.port=/dev/ttyACM0 \
    --robot.id=koheip_follower \
    --robot.cameras="{ top: {type: opencv, index_or_path: /dev/video0, width: 640, height: 480, fps: 30, fourcc: MJPG}}" \
    --teleop.type=so101_leader \
    --teleop.port=/dev/ttyACM1 \
    --teleop.id=koheip_leader \
    --display_data=true \
    --dataset.repo_id=YOUR_HF_NAME/so101_cube_to_tray \
    --dataset.no_stamp=true \
    --dataset.num_episodes=5 \
    --dataset.single_task="Put the red cube in the tray"
```

- キー操作：→ か `n` で次へ、← か `r` で撮り直し、Esc か `q` で終了してアップロード
- `--dataset.single_task` の文章は、後で言葉で指示するときの元になります。意味の分かる英文にしておく
- 物の置き場所・照明・カメラの位置は毎回そろえる

---

## STEP 10：ACT を学習する（WSL2 のローカル GPU）

```bash
lerobot-train \
  --dataset.repo_id=YOUR_HF_NAME/so101_cube_to_tray \
  --policy.type=act \
  --output_dir=outputs/train/act_cube_to_tray \
  --job_name=act_cube_to_tray \
  --policy.device=cuda \
  --policy.repo_id=YOUR_HF_NAME/act_cube_to_tray
```

- `--steps` を付けないと 10 万ステップ回ります。公式によると模倣学習はだいたい 5〜10 エポックで収束するので、時間がかかりすぎるなら `--steps` を小さくして試します
- 学習中に GPU のメモリが足りないエラーが出たら、`--batch_size` を小さくします
- 途中から再開する場合：

```bash
lerobot-train \
  --config_path=outputs/train/act_cube_to_tray/checkpoints/last/pretrained_model/train_config.json \
  --resume=true
```

---

## STEP 11：学習したモデルでアームを動かす

```bash
lerobot-rollout \
  --strategy.type=base \
  --policy.path=YOUR_HF_NAME/act_cube_to_tray \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=koheip_follower \
  --robot.cameras="{ top: {type: opencv, index_or_path: /dev/video0, width: 640, height: 480, fps: 30, fourcc: MJPG}}" \
  --task="Put the red cube in the tray" \
  --duration=60
```

- カメラの名前（`top`）と設定は、記録したときと同じにする
- 20 回試して成功回数を数え、計画表に記録する

**★ ゴール2：学習したモデルでアームが自分で動く。**

---

## 困ったとき

| 症状 | まず試すこと |
|---|---|
| `/dev/ttyACM0` が出てこない | Windows で `usbipd attach --wsl --busid <BUSID>` をやり直す。USB を抜き差ししたら毎回必要 |
| Permission denied | WSL2 で `id` を実行し、`dialout` と `video` が入っているか確認。なければ PowerShell で `wsl -u root usermod -aG dialout,video kohei` → `wsl --shutdown` |
| モーターが反応しない | 電源（5V）が挿さっているか。ジャンパーが B 側か。配線の向き |
| リーダーとフォロワーの動きがずれる | `--robot.id` / `--teleop.id` がキャリブレーション時と同じか。ずれが大きければキャリブレーションをやり直す |
| カメラが見つからない | カメラ（1-5）を attach したか。Windows 側のアプリがカメラを使っていないか |
| 映像が暗い・fps が 15 前後に落ちる | cam30.sh を実行し忘れている（自動露出に戻っている）。attach のたびに実行する |
| `Corrupt JPEG data` という警告 | フレームは読めているので無視してよい |
