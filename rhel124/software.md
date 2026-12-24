# 安裝和更新軟體

## 基本概念

| 名詞 | 意思 |
|------|------|
| 軟體套件（package） | 一個 `.rpm` 檔，裡面有程式、設定檔、說明文件和安裝時要跑的腳本 |
| 依賴（dependency） | 這個套件要能運作，**必須先裝好的其他套件** |
| 存放庫（repository，repo） | 放很多套件的地方，`yum` 會從這裡下載 |
| `rpm` | 低階工具，管理**單一套件**，不會自動處理依賴 |
| `yum` | 高階工具，從存放庫下載安裝，**自動處理依賴** |

```
你 ──yum install httpd──→ yum ──去存放庫下載──→ httpd + 需要的依賴 ──→ 安裝
```

| | `rpm` | `yum` |
|------|------|------|
| 從存放庫下載 | 不行，要自己先下載好檔案 | 可以 |
| 自動安裝依賴 | **不行**，缺少依賴就失敗 | **可以** |
| 主要用途 | **查詢**套件資訊 | **安裝、更新、刪除** |

- RHEL 8 的 `yum` 其實就是 `dnf`，兩個指令用法相同，打哪個都可以
- 查詢不用 root，安裝、更新、刪除要加 `sudo`

### 套件檔名怎麼看

```
coreutils - 8.30 - 4.el8 . x86_64 .rpm
    │        │       │       │
    │        │       │       └─ 架構（Arch）：適用的處理器
    │        │       └───────── 發行編號（Release）：第幾次打包
    │        └───────────────── 版本（Version）：軟體本身的版本
    └────────────────────────── 名稱（Name）
```

| 架構 | 意思 |
|------|------|
| `x86_64` | 64 位元 Intel / AMD |
| `aarch64` | 64 位元 ARM |
| `noarch` | 不限架構，都可以用 |

- 從存放庫安裝時**只要寫名稱**（`yum install httpd`），會自動裝最新版

## yum：安裝和管理軟體（重要）

### 查詢

```bash
yum list 'http*'              # 列出名稱符合的套件（已安裝 + 可安裝）
yum list installed            # 只列出已安裝的
yum search 關鍵字             # 搜尋名稱和摘要
yum search all 'web server'   # 連詳細描述也一起搜尋
yum info httpd                # 查看詳細資訊
yum provides /var/www/html    # 這個檔案或目錄是哪個套件提供的
```

- `yum list` 最右邊的欄位有 `@`（例如 `@rhel8-appstream`）代表**已經安裝**
- **想用的指令沒有安裝，又不知道套件名稱**，就用 `provides` 查：

```bash
yum provides '*/semanage'     # 查哪個套件有 semanage 這個指令
```

### 安裝、更新、刪除

```bash
sudo yum install httpd        # 安裝（連同依賴）
sudo yum install -y httpd     # 不詢問，直接回答 yes
sudo yum update httpd         # 更新指定的套件
sudo yum update               # 更新全部套件
sudo yum remove httpd         # 刪除
```

> **注意**：`yum remove` 會把**需要這個套件的其他套件也一起刪掉**。
> 按 `y` 之前，一定要看清楚要刪除的清單。

**安裝後要記得啟動服務**：裝好不代表會執行（服務管理見 [service.md](service.md)）

```bash
sudo yum install -y httpd
sudo systemctl enable --now httpd
```

### 更新核心（kernel）

核心比較特別，`yum update kernel` 是**多裝一個新的，舊的會保留**。新核心開不了機時，可以選舊的開機。

```bash
yum list kernel               # 列出已安裝和可安裝的核心
uname -r                      # 目前正在使用的核心版本
uname -a                      # 更完整的資訊
```

- 更新核心後要**重新開機**，才會使用新版本

### 群組：一次安裝一整套

```bash
yum group list                                    # 列出群組
yum group list hidden                             # 包含隱藏的群組
yum group info "RPM Development Tools"            # 看群組裡有哪些套件
sudo yum group install "RPM Development Tools"    # 安裝群組
```

| 群組裡的套件類型 | 會不會安裝 |
|------|------|
| Mandatory（必要） | 一定會 |
| Default（預設） | 會 |
| Optional（選用） | 不會，除非特別指定 |

- 群組名稱有空白，要用**引號**包起來

### 歷史紀錄和復原

```bash
sudo yum history              # 列出每次的操作，最前面的數字是 ID
sudo yum history info 6       # 看第 6 筆做了什麼
sudo yum history undo 6       # 復原第 6 筆（裝的會刪掉，刪的會裝回來）
```

- 安裝和刪除的紀錄檔在 `/var/log/dnf.rpm.log`

## 存放庫設定（考試重點）

設定檔放在 `/etc/yum.repos.d/`，檔名**一定要用 `.repo` 結尾**，不然不會被讀取。

### 查看存放庫

```bash
yum repolist                  # 已啟用的存放庫
yum repolist all              # 全部，包含停用的
```

### 方法一：自己寫設定檔

```bash
sudo vim /etc/yum.repos.d/errata.repo
```

```ini
[errata]
name=Red Hat Updates
baseurl=http://content.example.com/rhel8.0/x86_64/rhcsa-practice/errata
enabled=1
gpgcheck=0
```

| 設定 | 意思 |
|------|------|
| `[errata]` | 存放庫 ID，**不能重複**，不要有空白 |
| `name` | 說明文字 |
| `baseurl` | 存放庫的網址（`http://`、`ftp://`，本機資料夾用 `file:///`） |
| `enabled` | `1` 啟用、`0` 停用 |
| `gpgcheck` | `1` 檢查簽章、`0` 不檢查 |
| `gpgkey` | 金鑰的位置，`gpgcheck=1` 時使用 |

- 一個 `.repo` 檔裡可以寫好幾個存放庫，每個都用 `[ID]` 開頭
- 本機路徑是**三條斜線**：`file://` + `/mnt/BaseOS` = `file:///mnt/BaseOS`

### 方法二：用指令新增

```bash
sudo yum-config-manager --add-repo "http://content.example.com/rhel8.0/x86_64/rhcsa-practice/rht"
```

- 會自動在 `/etc/yum.repos.d/` 產生 `.repo` 檔
- 產生的檔案**沒有 `gpgcheck`**，不檢查簽章時要自己打開檔案加上 `gpgcheck=0`
- 找不到這個指令時，先安裝 `yum-utils`

### 啟用和停用

```bash
sudo yum-config-manager --enable errata      # 永久啟用（把 enabled 改成 1）
sudo yum-config-manager --disable errata     # 永久停用（把 enabled 改成 0）

sudo yum install 套件 --enablerepo=errata    # 只有這次啟用
sudo yum install 套件 --disablerepo=errata   # 只有這次停用
```

### GPG 簽章

用來確認套件**真的來自提供者，而且沒有被改過**。

```bash
sudo rpm --import 金鑰的網址或檔案    # 先匯入金鑰，才能安裝有簽章的套件
```

> **注意**：`gpgcheck=0` 和 `--nogpgcheck` 會跳過檢查，可能裝到被竄改的套件。
> 練習或題目要求時才用，正式環境要開啟檢查。

### 設定完要驗證

```bash
yum repolist all              # 有沒有出現，狀態是不是 enabled
yum list 套件名稱             # 找不找得到裡面的套件
```

**出現錯誤時檢查**

| 狀況 | 可能原因 |
|------|------|
| `repolist all` 沒看到 | 檔名不是 `.repo` 結尾，或放錯資料夾 |
| 下載失敗（Failed to download metadata） | `baseurl` 打錯，或網路不通（見 [network.md](network.md)） |
| 簽章錯誤（GPG check FAILED） | 沒有匯入金鑰，或 `gpgcheck`、`gpgkey` 設定錯誤 |
| 改好網址還是失敗 | 清除快取再試：`sudo yum clean all` |

## rpm：查詢套件

格式是 `rpm -q` 加上想查的項目（**q**uery）：

| 指令 | 作用 | 記法 |
|------|------|------|
| `rpm -qa` | 列出所有已安裝的套件 | **a**ll |
| `rpm -q 套件` | 有沒有安裝、是什麼版本 | **q**uery |
| `rpm -qi 套件` | 詳細資訊 | **i**nfo |
| `rpm -ql 套件` | 安裝了哪些檔案 | **l**ist |
| `rpm -qc 套件` | 只列出**設定檔** | **c**onfig |
| `rpm -qd 套件` | 只列出**說明文件** | **d**oc |
| `rpm -qf 檔案` | 這個檔案屬於哪個套件 | **f**ile |
| `rpm -q --scripts 套件` | 安裝、刪除時會執行的腳本 | |
| `rpm -q --changelog 套件` | 更新紀錄 | |

```bash
rpm -q yum                    # yum-4.0.9.2-4.el8.noarch
rpm -qc openssh-clients       # /etc/ssh/ssh_config ...
rpm -qf /etc/yum.repos.d      # redhat-release-8.0-0.39.el8.x86_64
rpm -qa | grep ssh            # 找出名稱有 ssh 的已安裝套件
```

**還沒安裝的 `.rpm` 檔**：加上 `-p`（**p**ackage），後面寫檔名

```bash
rpm -qip 檔名.rpm             # 看詳細資訊
rpm -qlp 檔名.rpm             # 看會安裝哪些檔案
rpm -qp --scripts 檔名.rpm    # 看會執行什麼腳本
```

| | `rpm -qf` | `yum provides` |
|------|------|------|
| 查詢範圍 | 只有**已安裝**的套件 | 已安裝 + **存放庫裡**的套件 |

### 安裝下載好的 .rpm 檔

```bash
sudo rpm -ivh 檔名.rpm             # i 安裝、v 顯示過程、h 顯示進度
sudo yum localinstall 檔名.rpm     # 會自動處理依賴（建議）
sudo yum install ./檔名.rpm        # 效果相同，要加上 ./
```

> **注意**：安裝時會用 **root 權限**執行套件裡的腳本，來路不明的 `.rpm` 不要裝。
> 不放心就先用 `rpm -qp --scripts` 檢查。

### 只取出檔案，不安裝

```bash
rpm2cpio 檔名.rpm | cpio -tv            # 只列出裡面的檔案
rpm2cpio 檔名.rpm | cpio -idv           # 全部取出到目前的資料夾
rpm2cpio 檔名.rpm | cpio -id "*txt"     # 只取出符合的檔案
```

- 用途：設定檔改壞了，想拿回一份原始的

## 模組：同一個軟體選擇不同版本

RHEL 8 的軟體分成兩個主要存放庫，**兩個都需要**：

| 存放庫 | 內容 |
|------|------|
| BaseOS | 作業系統的核心內容 |
| AppStream | 應用程式、程式語言、資料庫，**可以有多個版本** |

| 名詞 | 意思 | 例子 |
|------|------|------|
| 模組（module） | 一組相關的套件 | `postgresql` |
| 流（stream） | **版本**，同時只能啟用一個 | `9.6`、`10` |
| 設定檔（profile） | **用途**，決定要裝哪些套件 | `client`、`server` |

```
postgresql : 10 / server
    │         │     └─ profile：用途（省略就用預設）
    │         └─────── stream：版本（省略就用預設）
    └───────────────── 模組名稱
```

### 查看

```bash
yum module list                       # 列出所有模組
yum module list postgresql            # 只看一個模組
yum module list --installed           # 已安裝的模組
yum module info postgresql:10         # 詳細資訊
yum module info --profile postgresql:10   # 每個 profile 會裝哪些套件
```

```
Name        Stream      Profiles                 Summary
postgresql  10 [d][e]   client, server [d] [i]   PostgreSQL server and client ...
postgresql  9.6         client, server [d]       PostgreSQL server and client ...
```

| 標記 | 意思 |
|------|------|
| `[d]` | 預設（**d**efault） |
| `[e]` | 已啟用（**e**nabled） |
| `[x]` | 已停用（disabled） |
| `[i]` | 已安裝（**i**nstalled） |

### 安裝和移除

```bash
sudo yum module install httpd:2.4/common   # 指定版本和用途
sudo yum module install perl               # 全部用預設
sudo yum install @perl                     # 效果相同，@ 代表模組
sudo yum module enable perl:5.26           # 只啟用版本，不安裝
sudo yum module remove perl                # 移除套件（stream 仍然是啟用狀態）
sudo yum module disable perl               # 停用模組
```

### 切換版本

**先移除、再重設、最後裝新的**，不要直接安裝另一個版本：

```bash
sudo yum module remove postgresql          # 1. 移除舊版
sudo yum module reset postgresql           # 2. 重設 stream
sudo yum module install postgresql:10      # 3. 安裝新版
```

> **注意**：切換資料庫的版本前，**一定要先備份資料**，直接切換可能會遺失資料。

- 模組是 RHEL 8 的重點，RHEL 9 已經很少用，RHEL 10 不再使用

## 註冊系統（Red Hat 訂閱）

RHEL 要先註冊並取得訂閱，才能使用 Red Hat 官方的存放庫。CentOS、Rocky、AlmaLinux 不需要。

```bash
sudo subscription-manager register --username=帳號      # 註冊（接著輸入密碼）
sudo subscription-manager list --available              # 可以使用的訂閱
sudo subscription-manager attach --auto                 # 自動附加訂閱
sudo subscription-manager attach --pool=poolID          # 附加指定的訂閱
sudo subscription-manager list --consumed               # 正在使用的訂閱
sudo subscription-manager unregister                    # 取消註冊
```

| 步驟 | 作用 |
|------|------|
| 1. 註冊 | 把這台電腦連結到 Red Hat 帳號 |
| 2. 訂閱 | 取得下載和更新的權利 |
| 3. 啟用存放庫 | 選擇要用哪些存放庫 |

- 不要把密碼直接寫在指令裡（`--password=`），會留在歷史紀錄中
- 憑證存在 `/etc/pki/` 底下：`product`（已安裝的產品）、`consumer`（註冊的帳號）、`entitlement`（附加的訂閱）

## 常用情境速查

| 想做的事 | 指令 |
|------|------|
| 安裝軟體 | `sudo yum install 套件` |
| 更新全部 | `sudo yum update` |
| 刪除軟體 | `sudo yum remove 套件` |
| 不知道套件名稱 | `yum search 關鍵字` |
| 缺少某個指令，要裝什麼 | `yum provides '*/指令'` |
| 有沒有安裝 | `rpm -q 套件` |
| 設定檔在哪裡 | `rpm -qc 套件` |
| 這個檔案是誰裝的 | `rpm -qf 檔案` |
| 裝錯了想復原 | `sudo yum history` → `sudo yum history undo ID` |
| 查看存放庫 | `yum repolist all` |
| 安裝指定版本 | `sudo yum module install 模組:版本` |

> **考試重點**：考試常要求先**自己設定存放庫**，沒設好的話，後面要安裝軟體的題目都做不了。
> 把 `.repo` 檔的 5 行（`[ID]`、`name`、`baseurl`、`enabled`、`gpgcheck`）背熟，寫完用 `yum repolist all` 確認。
