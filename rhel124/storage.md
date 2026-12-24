# 儲存裝置、掛載與尋找檔案

目錄用途和重要檔案見 [filesystem.md](filesystem.md)。

## 基本概念

| 名詞 | 意思 |
|------|------|
| 區塊裝置（block device） | 硬碟、USB、光碟這類儲存裝置，在 `/dev` 底下以檔案表示 |
| 分割區（partition） | 把一顆硬碟切成幾塊，各自使用 |
| 檔案系統（filesystem） | 儲存檔案的格式，要先**格式化**才能用（例如 `xfs`、`ext4`） |
| 掛載（mount） | 把檔案系統**接到某個資料夾**，之後就從這個資料夾存取 |
| 掛載點（mount point） | 被接上去的那個資料夾 |

```
Windows：插上 USB → 出現 D 槽      → 打開 D:\
Linux：  插上 USB → 掛載到資料夾   → 打開 /mnt/usb
```

- Linux 沒有 C 槽、D 槽，所有裝置都接在同一棵 `/` 目錄樹底下

### 裝置名稱

| 裝置類型 | 整顆硬碟 | 分割區 |
|------|------|------|
| SATA / SAS / USB | `/dev/sda`、`/dev/sdb` | `/dev/sda1`、`/dev/sda2` |
| virtio（部分虛擬機） | `/dev/vda`、`/dev/vdb` | `/dev/vda1`、`/dev/vda2` |
| NVMe SSD | `/dev/nvme0n1` | `/dev/nvme0n1p1` |
| SD 卡 | `/dev/mmcblk0` | `/dev/mmcblk0p1` |
| 光碟機 | `/dev/sr0` | — |

```
/dev/sdb3
     │ │└─ 第 3 個分割區
     │ └── 第 2 顆硬碟（a 是第 1 顆、b 是第 2 顆）
     └──── SATA / SAS / USB 硬碟
```

- **沒有數字是整顆硬碟，有數字是分割區**（NVMe 和 SD 卡要看 `p` 後面的數字）
- 用 `ls -l` 看，最前面是 `b`，代表區塊裝置：`brw-rw----. 1 root disk 8, 1 ... /dev/sda1`

### LVM（邏輯磁碟）

把一個或多個硬碟**合併成一個大空間，再自由切割**，之後要調整大小比較方便。

```
硬碟 / 分割區 ──合併──→ 卷組（VG）──切割──→ 邏輯卷（LV）──→ 格式化、掛載
```

- 路徑是 `/dev/卷組/邏輯卷`，例如 `/dev/myvg/mylv`
- 也可能顯示成 `/dev/mapper/myvg-mylv`，是同一個東西

## 查看硬碟和空間

| 指令 | 回答的問題 |
|------|------|
| `lsblk` | **有哪些硬碟**和分割區？掛載在哪裡？ |
| `df -h` | 每個檔案系統**還剩多少空間**？ |
| `du -sh 目錄` | 這個目錄**用了多少空間**？ |

### lsblk：列出硬碟

```bash
lsblk              # 列出硬碟、分割區、大小、掛載點
lsblk -fp          # 加上檔案系統類型、UUID，並顯示完整路徑
```

```
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
vda    253:0    0   12G  0 disk
├─vda1 253:1    0    1G  0 part /boot
├─vda2 253:2    0    1G  0 part [SWAP]
└─vda3 253:3    0   11G  0 part /
vdb    253:16   0   64G  0 disk
└─vdb1 253:17   0   64G  0 part            ← 沒有掛載點，代表還沒掛載
```

### df：剩餘空間

```bash
df -h              # 全部
df -h /home        # 這個目錄在哪個檔案系統上，還剩多少空間
```

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/vda3       8.0G  1.4G  6.7G  17% /
/dev/vda1      1014M  166M  849M  17% /boot
tmpfs           915M     0  915M   0% /dev/shm
```

- `tmpfs`、`devtmpfs` 是放在**記憶體**裡的，重開機就會消失，看硬碟空間時可以忽略

### du：目錄用了多少

```bash
du -h /var/log                       # 列出每個子目錄的大小
du -sh /var/log                      # 只顯示總和（常用）
sudo du -h --max-depth=1 /var        # 只看第一層，找出誰佔最多空間
```

| 選項 | 單位 |
|------|------|
| `-h` | 以 1024 計算（KiB、MiB、GiB） |
| `-H` | 以 1000 計算（KB、MB、GB），硬碟廠商標示用這種 |

## 掛載：mount（重要）

需要 root 權限。

```bash
lsblk -fp                            # 1. 找出裝置名稱和 UUID
sudo mkdir /mnt/data                 # 2. 建立掛載點（資料夾要先存在）
sudo mount /dev/vdb1 /mnt/data       # 3. 掛載
df -h /mnt/data                      # 4. 確認
```

```
mount   /dev/vdb1   /mnt/data
           │            └─ 掛載點：要從哪個資料夾存取
           └─ 裝置：要掛載什麼
```

### 用 UUID 掛載

```bash
sudo mount UUID="46f543fd-78c9-4526-a857-244811be2d88" /mnt/data
```

| | 裝置名稱（`/dev/vdb1`） | UUID |
|------|------|------|
| 會不會變 | **可能會**，增減硬碟後順序可能改變 | 不會，除非重新格式化 |
| 適合 | 臨時使用 | 長期使用 |

### 注意事項

| 注意 | 說明 |
|------|------|
| 掛載點要用**空的資料夾** | 裡面原本的檔案會**暫時看不到**，卸載後會再出現，不是被刪除 |
| `mount` 只是**暫時的** | 重開機就沒了，要永久掛載需要寫進 `/etc/fstab` |
| 臨時掛載放在 `/mnt` 底下 | 建議建立子資料夾，例如 `/mnt/data` |

- 使用圖形桌面時，插入 USB 會**自動掛載**到 `/run/media/使用者名稱/磁碟名稱`

### 例子：掛載光碟

```bash
sudo mkdir -p /mnt/dvd
sudo mount /dev/sr0 /mnt/dvd         # 光碟是唯讀的，出現 write-protected 訊息是正常的
ls /mnt/dvd                          # RHEL 光碟會看到 BaseOS、AppStream
```

- 掛載後就能當作本機存放庫使用（設定方式見 [software.md](software.md)）

## 卸載：umount

```bash
sudo umount /mnt/data
```

- 指令是 **`umount`**，不是 `unmount`（沒有第一個 n）
- 拔掉 USB 之前**一定要先卸載**：資料可能還在記憶體裡沒寫進去，直接拔會損壞

### 出現 target is busy

```
umount: /mnt/data: target is busy.
```

代表**有程式正在使用**這個資料夾，最常見的原因是**你自己就在裡面**：

```bash
cd                                   # 1. 先離開這個資料夾
sudo umount /mnt/data                # 2. 再試一次
```

還是不行，就找出是誰在用：

```bash
sudo lsof /mnt/data                  # 列出正在使用的程式和 PID
```

- 等程式結束，或用 `kill` 結束它（見 [process.md](process.md)），再卸載

## 尋找檔案

| | `locate` | `find` |
|------|------|------|
| 搜尋方式 | 查事先建好的資料庫 | **即時**搜尋整個目錄 |
| 速度 | 很快 | 較慢 |
| 準確度 | 找不到剛建立的檔案 | **準確** |
| 搜尋條件 | 只有名稱和路徑 | 名稱、擁有者、權限、大小、時間、類型 |

### locate：快速找名稱

```bash
sudo updatedb                        # 更新資料庫（平常每天自動更新一次）
locate passwd                        # 名稱或路徑包含 passwd 的檔案
locate -i messages                   # 不分大小寫
locate -n 5 snow.png                 # 只顯示前 5 筆
```

- 沒有這個指令時，先安裝：`sudo yum install mlocate`，再執行 `sudo updatedb`

### find：依條件搜尋（考試重點）

```
find   /etc    -name '*.conf'
        │           └─ 條件
        └─ 從哪裡開始找（省略就是目前的資料夾）
```

- `find` 的選項只有**一個** `-`，寫成 `-name`，不是 `--name`
- 搜尋整個系統要加 `sudo`，不然會漏掉沒有權限的目錄
- 一般使用者可以在最後加上 `2>/dev/null`，隱藏權限不足的訊息

**名稱**

```bash
sudo find / -name sshd_config        # 名稱完全相同
sudo find / -name '*.txt'            # .txt 結尾
sudo find /etc -name '*pass*'        # 名稱中有 pass
sudo find / -iname '*messages*'      # 不分大小寫
```

- 使用 `*` 時**一定要加引號**，不然會先被 shell 展開

**擁有者**

```bash
sudo find / -user jumbo              # 擁有者是 jumbo
sudo find / -group mail              # 群組是 mail
sudo find / -uid 1000                # 用 UID 找
sudo find / -gid 1000                # 用 GID 找
sudo find / -user root -group mail   # 兩個條件都要符合
```

**類型**

| 選項 | 類型 |
|------|------|
| `-type f` | 一般檔案 |
| `-type d` | 目錄 |
| `-type l` | 軟連結 |
| `-type b` | 區塊裝置 |

```bash
sudo find /etc -type d               # 只找目錄
sudo find / -type f -links +1        # 有 2 個以上硬連結的檔案
```

**大小**（單位：`k`、`M`、`G`，注意 `k` 是小寫）

```bash
sudo find / -size +10M               # 大於 10 MB
sudo find / -size -10k               # 小於 10 KB
sudo find / -size +50M -size -100M   # 介於 50 MB 和 100 MB 之間
```

**修改時間**

```bash
sudo find / -mmin -150               # 150 分鐘「以內」改過
sudo find / -mmin +200               # 超過 200 分鐘「以前」改的
sudo find / -mtime -7                # 7 天以內改過
```

| 符號 | 大小 | 時間 |
|------|------|------|
| `+n` | 大於 n | 超過 n 以前 |
| `-n` | 小於 n | n 以內 |
| `n` | 剛好 n | 剛好在 n 之前 |

- `-mmin` 的單位是**分鐘**，`-mtime` 的單位是**天**
- 大小會**無條件進位**：`-size 1M` 會找到所有 1 MB 以下的檔案（空檔案除外）

**權限**

| 寫法 | 意思 |
|------|------|
| `-perm 764` | **完全等於** 764 |
| `-perm -324` | 這些權限**全部都要有**，多了沒關係 |
| `-perm /442` | 這些權限**有任何一個**就好 |

```bash
sudo find /home -perm 764            # 剛好是 rwxrw-r--
sudo find /home -perm -002           # 其他人可以寫入（有安全風險）
sudo find / -type f -perm -4000      # 有設定 SUID 的檔案
```

- 數字 `0` 代表**不檢查**這個位置，所以 `-002` 只看其他人的權限（權限數字見 [permission.md](permission.md)）

### 找到之後直接處理

```bash
find 起點 條件 -exec 指令 {} \;
```

| 部分 | 意思 |
|------|------|
| `{}` | 代表找到的每一個檔案 |
| `\;` | 指令的結尾，**前面要有空格** |

```bash
sudo find /etc -name '*.conf' -exec ls -l {} \;           # 列出詳細資訊
sudo find / -user jumbo -type f -exec cp -a {} /root/backup/ \;   # 全部複製到備份資料夾
sudo find /etc -name '*.conf' > result.txt                # 把結果存成檔案
```

- 複製前目的地要先存在：`sudo mkdir -p /root/backup`
- 不同資料夾裡的**同名檔案會互相覆蓋**，因為都複製到同一個資料夾

> **注意**：要用 `-exec rm` 刪除之前，**先不加 `-exec` 執行一次**，確認清單沒問題再刪。

## 常用情境速查

| 想做的事 | 指令 |
|------|------|
| 看有哪些硬碟 | `lsblk` |
| 看 UUID | `lsblk -fp` |
| 看剩餘空間 | `df -h` |
| 看資料夾多大 | `du -sh 目錄` |
| 掛載 | `sudo mount 裝置 掛載點` |
| 卸載 | `sudo umount 掛載點` |
| 無法卸載 | 先 `cd` 離開，再用 `sudo lsof 掛載點` 查 |
| 用名稱找檔案 | `sudo find / -name '名稱'` |
| 找某人的檔案 | `sudo find / -user 使用者` |
| 找大檔案 | `sudo find / -type f -size +100M` |
| 找最近改過的檔案 | `sudo find / -type f -mmin -60` |

> **考試重點**：常考「找出某使用者的所有檔案，複製到指定的資料夾」，
> 也就是 `find / -user 使用者 -type f -exec cp -a {} 目的地 \;`，要背熟。
