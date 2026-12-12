+++
date = '2026-12-12T10:00:00+08:00'
draft = false
title = 'OpenBMC, Hello World：從編譯到在 QEMU 跑起第一個 BMC'
tags = ['OpenBMC', 'BMC', '嵌入式系統', '教學']
description = 'OpenBMC 入門實作：認識 BMC 與 OpenBMC 架構，用 Yocto 編譯映像檔，在 QEMU 中啟動，並透過 Redfish、IPMI 與 D-Bus 和它互動。'
keywords = ['OpenBMC', 'BMC', 'Redfish', 'IPMI', 'D-Bus', 'Yocto', 'QEMU', '嵌入式系統']

[cover]
image = '/og/bmc-get-start.png'
+++

第一次接觸 OpenBMC 時，最常見的感覺是「東西太多」：Yocto、BitBake、D-Bus、Redfish、IPMI、上百個 `phosphor-*` repository，每個名詞都需要再查一次。

這篇文章不打算一次講完所有細節，而是先完成一個最小可用的流程，讓你對 OpenBMC 有具體的手感：

1. 了解 BMC 是什麼、OpenBMC 在做什麼
2. 認識 OpenBMC 的基本架構
3. 從原始碼編譯一份映像檔
4. 在 QEMU 中把 BMC 開機
5. 用 SSH、Redfish、IPMI 和 D-Bus 跟它互動

做完之後，你會有一台在自己電腦上跑起來的虛擬 BMC，可以當成後續學習與開發的實驗環境。

## 什麼是 BMC

BMC（Baseboard Management Controller）是伺服器主機板上一顆獨立的小型 SoC。它和主機的 CPU、作業系統分開運作，只要伺服器有接電，即使主機關機，BMC 仍然在工作。

它負責的事情大致包含：

- 遠端開機、關機、重新開機
- 監控溫度、電壓、風扇轉速等感測器
- 依溫度調整風扇轉速
- 記錄硬體事件與錯誤日誌
- 提供 Serial over LAN、遠端 KVM 等遠端維運功能
- 更新主機 BIOS 與 BMC 自己的韌體

常見的 BMC 晶片是 ASPEED 的 AST2500、AST2600 系列，內部是 ARM 核心，跑的是一套嵌入式 Linux。機房的維運人員就是透過 BMC，在不進機房的情況下管理成千上萬台伺服器。

## 什麼是 OpenBMC

傳統上，BMC 韌體多半是各家廠商的封閉實作，功能、介面和品質差異很大。OpenBMC 是 Linux Foundation 底下的開源專案，目標是提供一套開放、可客製化的 BMC 韌體，參與者包含多家雲端服務商、伺服器廠商與晶片廠商。

從開發者的角度來看，OpenBMC 有幾個重要特性：

- **以 Yocto / OpenEmbedded 為基礎**：整個韌體是用 BitBake 從原始碼建置出來的 Linux 發行版
- **以 systemd 管理服務**：每個功能都是一個獨立的 daemon
- **以 D-Bus 作為內部溝通中心**：服務之間不直接呼叫，而是透過 D-Bus 上的物件與屬性交換資料
- **標準化的對外介面**：提供 Redfish、IPMI、Web UI 等管理介面

## OpenBMC 的基本架構

理解 OpenBMC 最重要的一個觀念是：**D-Bus 是整個系統的資料中心**。

可以把它想成這樣的分層：

```text
            使用者 / 管理系統
     ┌──────────┬──────────┬──────────┐
     │ Redfish  │   IPMI   │  Web UI  │   對外介面
     │ (bmcweb) │ (ipmid)  │ (webui)  │
     └────┬─────┴────┬─────┴────┬─────┘
          │          │          │
   ═══════╧══════════╧══════════╧═══════   D-Bus
          │          │          │
     ┌────┴────┬─────┴────┬─────┴────┐
     │ 感測器   │ 電源狀態 │ 事件日誌 │   各種服務 daemon
     └────┬────┴─────┬────┴─────┬────┘
          │          │          │
     ─────┴──────────┴──────────┴─────
        Linux kernel / 驅動 / 硬體
```

幾個常見的元件：

| 元件 | 負責的事情 |
|---|---|
| `bmcweb` | Redfish API 與 Web 伺服器 |
| `phosphor-host-ipmid` / `phosphor-net-ipmid` | IPMI 指令處理與 IPMI over LAN |
| `phosphor-state-manager` | BMC、主機、機箱的電源狀態 |
| `dbus-sensors` | 讀取硬體感測器並發佈到 D-Bus |
| `entity-manager` | 依設定檔描述平台上有哪些硬體 |
| `phosphor-logging` | 事件與錯誤日誌 |
| `webui-vue` | 瀏覽器操作介面 |

舉例來說，當你用 Redfish 查詢溫度時，`bmcweb` 並不會自己去讀硬體，而是到 D-Bus 上找感測器物件，讀取它的屬性再轉成 Redfish 格式回傳。理解這個流程後，大部分元件的角色就清楚了：**有人負責把資料放上 D-Bus，有人負責把 D-Bus 上的資料翻譯成對外介面。**

## 開始前需要準備什麼

OpenBMC 的建置需要一台 Linux 主機，官方主要以 Ubuntu 與 Fedora 為例。這篇以 Ubuntu 為例，建議規格：

- 至少 4 核心 CPU、16 GB 記憶體
- 至少 100 GB 可用硬碟空間
- 穩定的網路（第一次建置會下載大量原始碼）

如果你使用 macOS，建議開一台 Ubuntu 虛擬機或使用 Linux 伺服器來建置。

先安裝建置需要的套件：

```bash
sudo apt update
sudo apt install git python3 gcc g++ make file wget gawk diffstat \
    bzip2 cpio chrpath zstd lz4 qemu-system-arm
```

不同 Ubuntu 版本需要的套件可能略有差異，遇到缺少的套件時，請以 [openbmc/openbmc](https://github.com/openbmc/openbmc) README 的清單為準。

## 第一步：取得原始碼

```bash
git clone https://github.com/openbmc/openbmc.git
cd openbmc
```

這個 repository 本身不包含所有服務的程式碼，而是 Yocto 的 layer 與 recipe 集合。各個元件的原始碼會在建置時依 recipe 從各自的 repository 下載。

目錄中幾個值得先認識的位置：

- `meta-phosphor/`：OpenBMC 共用的核心 layer
- `meta-<廠商>/`：各家廠商與平台的 layer，例如 `meta-ibm`、`meta-aspeed`
- `setup`：用來選擇目標機型並初始化建置環境的腳本

## 第二步：選擇目標機型

OpenBMC 支援很多實體平台。學習時建議選擇 QEMU 有模擬支援的機型，這裡使用 `romulus`，它是一台使用 AST2500 的 IBM 參考平台，也是官方開發環境文件中常用的範例。

```bash
. setup romulus
```

注意前面的 `.`：這個腳本需要用 `source` 的方式執行，才能設定目前 shell 的環境變數。執行後會自動進入 `build/romulus` 目錄。

想看有哪些機型可以選，可以直接執行：

```bash
. setup
```

## 第三步：編譯映像檔

```bash
bitbake obmc-phosphor-image
```

`obmc-phosphor-image` 是 OpenBMC 標準的映像檔 target。第一次建置會從頭編譯 toolchain、kernel 與所有套件，依機器效能可能需要數小時，這是正常的。之後只修改部分元件時，BitBake 會利用快取，速度會快很多。

建置成功後，映像檔會放在：

```text
build/romulus/tmp/deploy/images/romulus/
```

其中 `obmc-phosphor-image-romulus.static.mtd` 就是完整的 flash 映像檔，等一下會給 QEMU 使用。

## 第四步：在 QEMU 中啟動 BMC

回到 `openbmc` 目錄，執行：

```bash
qemu-system-arm -m 256 -M romulus-bmc -nographic \
    -drive file=build/romulus/tmp/deploy/images/romulus/obmc-phosphor-image-romulus.static.mtd,format=raw,if=mtd \
    -net nic \
    -net user,hostfwd=:127.0.0.1:2222-:22,hostfwd=:127.0.0.1:2443-:443,hostfwd=udp:127.0.0.1:2623-:623,hostname=qemu
```

這行指令的重點：

- `-M romulus-bmc`：模擬 Romulus 的 BMC 硬體
- `-drive ...,if=mtd`：把映像檔當成 BMC 的 SPI flash
- `hostfwd`：把本機的連接埠轉送到虛擬 BMC
  - `2222` → SSH（22）
  - `2443` → HTTPS / Redfish（443）
  - `2623` → IPMI over LAN（UDP 623）

開機需要一點時間，看到登入提示後，就可以用預設帳號登入：

```text
帳號：root
密碼：0penBmc
```

注意密碼的第一個字是數字 `0`，不是英文字母 `O`。

要離開 QEMU，按下 `Ctrl + a` 後再按 `x`。

## 第五步：和 BMC 互動

BMC 開機後，另開一個終端機，試試幾種常見的管理方式。

### 用 SSH 登入

```bash
ssh -p 2222 root@127.0.0.1
```

登入後可以先看看 BMC 目前的狀態：

```bash
obmcutil state
```

這會顯示 BMC、主機與機箱目前的狀態，例如 BMC 是否已經 `Ready`、主機電源是開還是關。

### 用 Redfish 查詢

Redfish 是目前主流的伺服器管理 RESTful API，OpenBMC 由 `bmcweb` 提供：

```bash
curl -k -u root:0penBmc https://127.0.0.1:2443/redfish/v1/
```

這是 Redfish 的入口，回傳的 JSON 會列出可以存取的資源。接著可以查詢 BMC 本身的資訊：

```bash
curl -k -u root:0penBmc https://127.0.0.1:2443/redfish/v1/Managers/bmc
```

`-k` 是因為 BMC 預設使用自簽憑證，正式環境中不建議這樣略過憑證檢查。

你也可以用瀏覽器打開 `https://127.0.0.1:2443`，用同一組帳號密碼登入 Web UI。

### 用 IPMI 查詢

IPMI 是比較早期但仍然廣泛使用的管理協定。安裝 `ipmitool` 後執行：

```bash
ipmitool -I lanplus -H 127.0.0.1 -p 2623 -U root -P 0penBmc -C 17 mc info
```

`-C 17` 指定加密套件（cipher suite），OpenBMC 預設要求使用較安全的 17 號套件。成功的話會看到 BMC 的韌體版本與裝置資訊。

### 直接看 D-Bus

前面提到 D-Bus 是 OpenBMC 的資料中心，所以最值得親眼看看的，就是 D-Bus 上有什麼。在 BMC 的 SSH 中執行：

```bash
busctl list | grep xyz.openbmc_project
```

這會列出所有 OpenBMC 服務在 D-Bus 上註冊的名稱。挑一個來看它的物件樹：

```bash
busctl tree xyz.openbmc_project.State.BMC
```

再讀取 BMC 目前的狀態屬性：

```bash
busctl get-property xyz.openbmc_project.State.BMC \
    /xyz/openbmc_project/state/bmc0 \
    xyz.openbmc_project.State.BMC CurrentBMCState
```

你會發現，這裡讀到的值和 `obmcutil state`、Redfish 回傳的 BMC 狀態是一致的。這就是 OpenBMC 架構的核心：**不同介面看到的是同一份 D-Bus 資料**。

## 常見問題

### 第一次建置失敗怎麼辦

大部分問題來自三個地方：

- 缺少主機套件：依錯誤訊息補裝，再重新執行 `bitbake`
- 硬碟空間不足：建置目錄很容易超過數十 GB
- 網路中斷導致下載失敗：直接重新執行 `bitbake`，它會從中斷的地方繼續

### 為什麼 QEMU 開機後連不上 Redfish

BMC 的服務是依序啟動的，看到登入提示不代表所有服務都已就緒。可以先用 SSH 登入，執行 `obmcutil state`，確認 BMC 狀態是 `Ready` 之後再試。

### 一定要自己編譯嗎

如果只是想先看看 OpenBMC 長什麼樣子，可以參考 [openbmc/docs](https://github.com/openbmc/docs) 中的開發環境說明，裡面有使用預先建置映像檔的方式。不過自己編譯一次，對理解 Yocto 與整個建置流程很有幫助，之後要修改元件時也一定會用到。

## 下一步可以學什麼

跑起第一個 BMC 之後，可以依照興趣往下深入：

- **修改一個元件**：用 Yocto 的 `devtool modify` 修改 `bmcweb` 或其他服務，重新建置並在 QEMU 中驗證
- **D-Bus 介面定義**：閱讀 `phosphor-dbus-interfaces`，了解各種物件與屬性的規格
- **平台移植**：研究 `entity-manager` 的 JSON 設定，以及新平台需要哪些 layer 與 device tree
- **Redfish 規格**：對照 DMTF 的 Redfish 規格，了解 `bmcweb` 實作了哪些資源

## 結語

OpenBMC 一開始看起來很龐大，但它的設計其實很一致：每個服務各自負責一件事，透過 D-Bus 交換資料，再由 Redfish、IPMI、Web UI 把資料提供給外部。

第一步不需要搞懂每一個 repository。先把映像檔編譯出來、在 QEMU 中開機、用幾種介面查到同一份資料，就已經掌握了 OpenBMC 最核心的運作方式。之後無論是修改服務、移植平台，還是除錯，都可以從「這份資料在 D-Bus 上的哪裡」開始思考。
