# RL78／F24 CAN Bootloader

[繁體中文](README.zh-TW.md) | [English](README.md)

Renesas RL78／F24 R7F124FPJ5xFB 的 CAN 自我燒錄 Bootloader。

Startup、linker、metadata 與 App IRQ 編寫可由 [Boot／App 移植指南（繁中）](https://released.github.io/slide_boot_loader_for_RL78/#boot-app-porting)及 [C-header Device 實作指南](https://released.github.io/slide_boot_loader_for_RL78/#device-metadata-vector-workshop)開始。

## 可重用的固定 IRQ 契約

Boot 透過產生的 assembly 擁有全部 61 個一般 physical vectors `0x04..0x7C`。Owner `0xAA` 選 Boot handlers，`0x55` 轉送至固定 App table。Reset 保留在 Boot，physical BRK `0x7E` 不轉送。

- Timer 使用 TAU0 channel 1，vector `0x2E`（`INTTM01`）。
- 相容 App 在自己的 `app_irq_handlers.h` 與 CS+ source list 加入 ISR，再僅重建／更新 App。
- ISR 必須為 global，使用 `#pragma interrupt` 且不帶 `vect=`，以 RETI 返回。Boot／App 分別 link，因此兩邊都可使用 `Device_TimerIsr` 作為 function 名稱。

- 相容條件包含 MCU／Flash、IRQ ABI、no-init RAM／startup、metadata／CRC 及 CAN INFO／ENTER 行為。
- 未使用的 interrupt sources 保持 masked。Default RETI 不會清除其 interrupt cause。
- 詳見 [interrupt ownership](https://released.github.io/slide_boot_loader_for_RL78/#device-irq-ownership)。

## 支援的設定

一般 Classical 500K 更新、END CRC、reset 後 APP_READY／live identity 與 App UART counter 已驗證，見[更新結果與 UART 擷取](https://released.github.io/slide_simple_renesas_isp_tool/#f24-device-update-example)。其他 rates、額外 IRQ、壓力、取消、斷線與斷電須依各自 acceptance 紀錄判定。

- Boot UART 預設關閉（`CAN_BOOT_DEBUG_UART=0U`）。Compact metadata diagnostics 預設為 `BAD_IMAGE`（`IMAGE_METADATA_DETAILED_STATUS=0U`），所有 validation checks 均保留。
- 選用診斷取決於 live capabilities，此 Boot 不宣告 read-only VERIFY。
- App 在初始化完成且觀察到 timer IRQ 後提供 APP_READY。

## 公開範例與 checkout 配置

- [CAN Transfer 量測](https://github.com/released/RL78_F24_CAN_Transfer)
- [本 Boot 工程](https://github.com/released/RL78_F24_Boot_loader_CAN)
- [配對 App 工程](https://github.com/released/RL78_F24_Boot_loader_CAN_app)
- [Tool 操作](https://released.github.io/slide_simple_renesas_isp_tool/#mcu-can-device)

每個工程都擁有本地 HAL APIs、設定與建置工具。

初次產生合併 `boot_app.hex` 時先建置 Boot，再建置 App。相容的 App-only 發布不重建 Boot。只有更新合併安裝映像時才需要 Boot MOT／map，App-only 封裝不需要。

## 硬體與 CAN 設定

| 項目 | 設定 |
| --- | --- |
| MCU | R7F124FPJ5xFB，256 KiB code flash、24 KiB RAM |
| Clock | X1 4 MHz → PLL 80 MHz → CPU／CAN 40 MHz |
| CAN | Classical、standard 11-bit IDs、500 kbit/s |
| Timing | BRP register 3，20 TQ，TSEG1=15、TSEG2=4、SJW=1，sample point 80% |
| Pins | P10 TX／P11 RX，P12 LOW 啟用 transceiver normal operation |
| 更新 IDs | Request `0x700`／response `0x701`，raw data `0x720..0x727` |
| 映像契約 | Target `0xF24B`、IRQ ABI F2V1、CAN protocol 5、image format 6 |
| Debug UART0 | Transfer／App：115200 8-N-1，P15 TX／P16 RX |
| Recovery input | SW1：P137，active LOW |
| LEDs | P66／P67，active LOW |

板級參考：[RL78／F24 Target Board](https://www.renesas.com/en/products/microcontrollers-microprocessors/rl78-low-power-8-16-bit-mcus/rtk7f124fpc01000bj-rl78f24-r7f124fpj-target-board)。須確認 transceiver 電源／standby、共地與終端電阻。Log 的 P12 state 不代表電源電壓量測。

- CAN 以 polling 處理 FIFO／TX results，interval timer 使用實際 ISR。
- `hal/device/f24_device_config.h` 是 clock／timing override 的 compiler preinclude。`can_boot_config.h` 負責 protocol IDs、rate declarations 與 filters。
- 250K／500K／1M 設定依 [Device bitrate 程序](https://released.github.io/slide_boot_loader_for_RL78/#device-can-bitrate)處理，並重建、安裝相配的 Boot／App。Tool 下拉選單不會重新設定 Device firmware。

## 記憶體配置與 metadata

| 範圍 | 用途 |
| --- | --- |
| `0x00000..0x01FFF` | 8 KiB Boot、physical vectors 與 option bytes |
| `0x02000..0x020FF` | 64 個四-byte App branch entries |
| `0x02100..0x0217F` | 128-byte metadata core |
| `0x02180..0x021FF` | 128 reserved bytes，`0xFF` |
| `0x02200..linked end` | App startup／code／constants |
| 映像最後四 bytes | Little-endian CRC32，不計入自身計算 |
| `0x3FC00..0x3FFFF` | 受保護的最後 1 KiB，不在更新範圍 |
| `0xFF710..0xFF71F` RAM | No-init owner 與一次性 handoff／update／ENTER signatures |

App capacity 為 `0x3DC00`（252928）bytes，不要求每次都使用完整長度。封裝由 linked sections 推導四-byte 對齊的映像長度，再附加 CRC32。Boot 封裝限制為 8 KiB，且至少保留 512 bytes 未使用空間。

| 檔案 | 職責 |
| --- | --- |
| `image_metadata_config.h` | Format、MCU／Flash、policy、IRQ ABI 與 Boot identity |
| `can_boot_config.h` | CAN routing、compiled rate declarations 與 protocol |
| `boot_app_handoff.h` | No-init RAM、owner 與 signatures |
| App `app_image_config.h` | App release identity 與 version policy |
| App `app_irq_handlers.h` | App 本地 physical-vector 至 ISR 的 mapping |

`image_metadata.c/.h` 獨立編譯，負責 metadata decode／validation。`image_metadata_profile.c` 提供 expected fields。CAN staging 與 Flash operations 分開處理，見 [metadata APIs](https://released.github.io/slide_boot_loader_for_RL78/#device-metadata-parser)及 [byte／address 參考](https://released.github.io/slide_boot_loader_for_RL78/#flash-metadata-can-reference)。

## Boot 判斷

Board 初始化後，Boot 驗證 metadata、全部 64 個 branch entries，以及宣告映像扣除 trailer 的 CRC32。Branches 必須指向映像內的 code。只有檢查通過，且無 ENTER signature 或 active SW1 要求停留 Boot，才啟動 App。

- 無效映像、SW1 與 App ENTER 都會保留 Boot。Clock failure 阻止後續執行，recovery 期間 CAN 初始化失敗則禁止 programming。
- 從有效 App ENTER 後，accepted START 前有 30 秒 inactivity window。接受的 request traffic 會刷新 timer，到期後重新驗證 App 再返回。
- Invalid-App recovery 或僅由 SW1 進入 Boot 時，不啟用此 timer。

- Accepted START 後，timeout、ABORT 或 fatal update error 都會留在 Boot。
- 成功 END 會驗證 metadata／CRC、記錄更新 provenance 並 reset。Reset 後重做 installed-image 檢查，再 handoff。
- 完整 gate／timeout 說明見 [Device Boot 流程](https://released.github.io/slide_boot_loader_for_RL78/#f24-can-device)。

- CAN v5 在 RAM 暫存全部 256 metadata bytes：先 RESET `0x0A`、依序 METADATA `0x08` chunks，再 SEAL `0x09`，完成後才 START。
- Data 使用 64-byte blocks：BEGIN `0x0B`、`0x720..0x727` 上的 raw frames、COMMIT `0x0C`，每個 block 一次 ACK。
- CRC／sequence 檢查先於寫入，重送最後 committed block 不會再次寫 Flash。詳見 [CAN 更新流程](https://released.github.io/slide_simple_renesas_isp_tool/#can-update-walkthrough)。

## 建置與產物

以 CS+ 與 CC-RL 開啟此工程的 `.mtpj`，執行 **Build / Rebuild**。既有工程建置 hooks 會自動執行。

<details><summary>選用命令列建置</summary>

可直接使用 CS+／CC-RL 建置，不需要 Python 或 SRecord。以下為使用 Windows PowerShell 5.1／.NET，在此 Boot 目錄執行的替代入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

</details>

- Helper 建置所選工程、檢查 CS+ summary 並封裝產物。CS+ pre／post-build hooks 執行 `tools/prepare_projects.ps1` 與 `tools/package_images.ps1`。
- SC 重新產生後，在建置前調整所選工程的 projection。一般 App 工作在 App 工程使用 **Rebuild**，保留 Boot。

| 檔案 | 用途 |
| --- | --- |
| `DefaultBuild/boot0000_1FFF.hex` | 以燒錄器安裝的 Boot-only 映像 |
| `DefaultBuild/RL78_F24_Boot_loader_CAN.mot`／`.map` | 本地 compiler／section／RFD 檢查及合併映像輸入 |
| App 根目錄 `boot_app.hex` | 初次合併 Boot／App 安裝 |
| App `DefaultBuild/RL78_F24_Boot_loader_CAN_app_update.bin` | Tool CAN App 更新 |

Git 發布時 DefaultBuild 只保留 Boot HEX，`tmp/` logs／tests 留在本地。[發布流程](https://github.com/released/simple_renesas_isp_tool/blob/main/docs/GITHUB_PUBLISH_zh-TW.md)封存其他產物。整理產物後，須重新建置才能執行 artifact tests 或重新產生合併映像。

## Recovery 與限制

完整映像 CRC 讀取使用 32-bit byte-address 運算，跨越 64 KiB Flash 邊界。Image range、trailer address 與移植檢查見 [CRC 位址參考](https://released.github.io/slide_boot_loader_for_RL78/#image-crc-linear-address)。

- F24 RFD library 從 RAM 執行必要的 programming code，封裝會驗證其 execution／reference ranges。
- 更新排除 Boot 與最後 1 KiB，App erase block 為 1 KiB。
- CRC32 偵測毀損，不提供真偽認證。本專案未提供 signatures、encryption 或第二映像 rollback bank。
- 有效 installed App 控制一般版本排序：`APP_IMAGE_VERSION_CONTROL=0U` 允許任意版本，`1U` 允許同版／新版。只比較 App major／minor／patch，不比較 build date 或 Boot version。Invalid-App recovery 沒有獨立的 persistent version floor。
- 刻意降版使用[單次更新維護操作](https://released.github.io/slide_simple_renesas_isp_tool/#force-old-version)，其餘 identity／policy／partition／IRQ／CRC gates 仍有效。
- 整合 debug 從 reset 經 Boot 啟動，載入 App symbols 時保留 physical vectors／option bytes。Build／model 結果及一般更新證據不代表所有 debugger、IRQ 或 power 情境都已驗證。

## 主要檔案

| 檔案 | 職責 |
| --- | --- |
| `custom_func.c` | Installed-image gates、recovery 與 handoff |
| `hal/isp/can_boot_transport.c`／`can_boot_block.inc` | CAN staging 與 block state machine |
| `hal/image/image_metadata.c`／`.h`／`hal/image/image_metadata_profile.c` | 獨立 metadata validator 與 expected fields |
| `image_metadata_config.h`／`can_boot_config.h`／`boot_app_handoff.h` | Image、CAN 與 RAM 契約 |
| `hal/device/device_board.c`／`hal/can/device_can.c`／`hal/device/f24_clock.c` | Board、timer、CAN polling 與有界 clock 設定 |
| `hal/flash/f24_flash.c`／`RFDRL78T02/` | Flash wrapper 與 RFD library |
| `hal/image/sw_crc32.c`／`.h` | 完整映像 CRC32 |
| `tools/prepare_projects.ps1`／`tools/package_images.ps1` | 工程／vector 產生與封裝 |

[Acceptance matrix](https://released.github.io/slide_simple_renesas_isp_tool/#update-confirmation)分別記錄一般更新、高速率與故障測試的證據。

## 工程入口

- `custom_func.c` 提供 `hardware_init()` 初始化與 `loop()` 前景服務。應用程式的初始化與前景工作放在這些 callback，保留既有通訊 service 呼叫。
- 所選的 main／startup adapter 管理入口與交接。
- 產生的周邊原始檔留在 `src/`。使用 Code Generator 或 Smart Configurator 後，保留 MTPJ 的來源檔選擇，再重建檢查映像與向量。

## 專案配置與獨立建置

此專案包含自己的來源碼、設定 header 與建置工具，不需要相鄰的 Boot、App 或 Transfer checkout 才能編譯。資料夾名稱須與 `.mtpj` 檔名相符，必要時移除 ZIP 下載附加的尾碼。可在 CS+ 執行 Rebuild，或使用以下本地 PowerShell 入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

| 位置 | 責任 |
| --- | --- |
| `custom_func.c` | `hardware_init()` 初始化、`loop()` 週期工作與 runtime orchestration |
| `hal/can` | 此專案使用的 CAN service、controller driver 與 adapter |
| `hal/device` | Device、clock、peripheral 與 CPU handoff APIs |
| `hal/image` | Metadata parser／profile、映像驗證與軟體 CRC |
| `hal/flash` | 所選映像需要的 Flash 存取與 geometry APIs |
| `hal/isp` | Update／Transfer protocol 與 transport APIs |
| 根目錄設定 header | 本地 MCU／Flash、handoff 與通訊契約 |
| `tools` 與根目錄 PowerShell helpers | 本地 metadata／IRQ 產生與已連結映像檢查 |
| `src` | Code Generator 或 Smart Configurator 周邊原始碼 |

- 只有目前 CS+ 專案設定註冊的原始檔會參與連結。
- 產生的 main／vector 實作不得成為第二個有效入口。
- 程式碼產生後，保留 `custom_func.c` callbacks 與所選 startup adapter。

- Boot 與 App 各自持有本地契約。安裝配對映像時，MCU、Flash layout、image format、IRQ ABI、handoff 與通訊設定須相容。
- App release 在 App 專案的 `app_image_config.h` 與 `app_irq_handlers.h` 編輯。重建所選 App 後，重新產生 metadata、vectors、update BIN 與 timing BINs。
- App-only 建置不需要 Boot sources，也不改寫 Boot。選用的合併映像封裝可在 validated Boot artifacts 存在時讀取它們。

## 角色與啟動流程

- 角色：Boot。
- [F24／CAN Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RL78/architecture.html#boot-flow-f24-can)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
