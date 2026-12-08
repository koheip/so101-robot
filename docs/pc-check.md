# PC環境の調査依頼（grockbot 向け）

## 目的

ロボットアーム **SO-101** を **LeRobot**（Hugging Face のロボット学習ライブラリ）で動かすために、このPC（Windows 11 / x64）で何ができるかを調べてください。
結論として「Windows のまま進めるか」「WSL2（Windows上のLinux）を使うか」を決めたいです。

参考:
- LeRobot のインストール手順: https://huggingface.co/docs/lerobot/installation
- SO-101 のセットアップ: https://huggingface.co/docs/lerobot/so101
- 進めている講座（Ubuntu 22.04 以上が前提）: https://wiki.seeedstudio.com/ja/robotics/soarm_sim2real_vla_chapter_7/

## 守ってほしいこと

- **システムの設定は変えない**。WSL のインストール・Linux ディストリの追加・ドライバの更新・BIOS の変更はしないで、「必要そう」と報告するだけにする
- 作ってよいのは、手順3の **新しい conda 環境 `lerobot` だけ**。既存の環境（base など）には何も入れない
- 管理者権限が必要なコマンドが出てきたら、実行せずに報告する

## 手順1：PCの性能を調べる（読むだけ）

PowerShell で次を実行して、結果を記録してください。

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, OSArchitecture
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
[math]::Round((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1GB, 1)
Get-CimInstance Win32_VideoController | Select-Object Name, DriverVersion
nvidia-smi
Get-PSDrive -PSProvider FileSystem | Select-Object Name, @{n='FreeGB';e={[math]::Round($_.Free/1GB,1)}}, @{n='UsedGB';e={[math]::Round($_.Used/1GB,1)}}
Get-PnpDevice -Class Camera -ErrorAction SilentlyContinue | Select-Object FriendlyName, Status
```

- `nvidia-smi` がエラーなら「NVIDIA の GPU なし（またはドライバなし）」と書く
- GPU のメモリ（VRAM）が何 GB かは必ず書く

## 手順2：WSL とツールの状態を調べる（読むだけ）

```powershell
wsl --status
wsl -l -v
usbipd --version
conda --version
python --version
git --version
```

- `usbipd` は WSL から USB 機器（ロボットのモーター基板）を使うためのツール。入っていなければ「なし」でよい（入れない）

## 手順3：Windows のままで LeRobot が動くか試す

1. 上の「LeRobot のインストール手順」のページで、**指定されている Python のバージョン**を確認する
2. そのバージョンで、新しい conda 環境を作る

```powershell
conda create -n lerobot python=<公式が指定するバージョン> -y
conda activate lerobot
pip install "lerobot[feetech]"
```

3. 動作確認（ロボットはまだ届いていないので、つながなくてよい）

```powershell
python -c "import lerobot; print(lerobot.__version__)"
lerobot-find-port
lerobot-calibrate --help
```

- `lerobot-find-port` は途中で「USB を抜いてください」と聞かれるので、ポートの一覧が出たところで Ctrl+C で止めてよい
- エラーが出たら、エラー文をそのまま貼る

## 返してほしい形式

### 1. PCの性能

| 項目 | 結果 |
|---|---|
| OS とバージョン | |
| CPU（コア数） | |
| メモリ（GB） | |
| GPU の名前 | |
| GPU のメモリ（GB） | |
| NVIDIA ドライバ / CUDA のバージョン（nvidia-smi） | |
| 各ドライブの空き容量（GB） | |
| つながっているカメラ | |

### 2. ツールの状態

| 項目 | 結果（バージョン or なし） |
|---|---|
| WSL（バージョン、入っているディストリ） | |
| usbipd | |
| conda | |
| Python | |
| git | |

### 3. LeRobot の動作確認

| 確認 | 結果（OK / エラー） | エラー文 |
|---|---|---|
| pip install "lerobot[feetech]" | | |
| import lerobot（バージョン） | | |
| lerobot-find-port | | |
| lerobot-calibrate --help | | |

### 4. 最後にまとめてほしいこと

- Windows のままで LeRobot が問題なく使えそうか
- 空き容量が 100GB 以上あるドライブはどれか
- GPU で ACT の学習ができそうか（VRAM 8GB 以上が目安。足りなければ Google Colab で学習する）
- 実行しなかった（管理者権限が必要だった）コマンドがあれば、その一覧
