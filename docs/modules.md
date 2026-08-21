# Modules

HydraCup 共有 25 個模組，位於 `lib/` 目錄下。每個模組對應一個 `.h` 標頭與 `.cpp` 實作；
其中 `Hal`、`HttpAuth`、`HttpServerSupport` 是 ESP-IDF runtime 與 HTTP 安全邏輯的共用基礎模組。

---

## AppState

**職責**：保留控制 domain 內部狀態與少量 atomic worker 狀態。跨 task 的 Dashboard
讀取改由 `RuntimeCoordinator` 發布一致快照，不直接把 `AppState` 當同步機制。

**位置**：`lib/AppState/AppState.h`

| 欄位 | 型別 | 預設 | 說明 |
|------|------|------|------|
| `mode` | `AppMode` | `BOOT` | 運行模式（BOOT / AP_MODE / NORMAL） |
| `fsOk` | bool | false | `/webfs` LittleFS mount 可用 |
| `logFsOk` | bool | false | `/logfs` LittleFS mount 可用 |
| `oledOk` | bool | false | OLED 初始化成功 |
| `hx711Ok` | bool | false | HX711 初始化成功 |
| `buzzerOk` | bool | false | 蜂鳴器初始化成功 |
| `wifiConnected` | bool | false | WiFi 連線狀態 |
| `ntpSynced` | bool | false | NTP 同步狀態 |
| `weightGrams` | float | 0.0 | 目前秤重（g） |
| `cupState` | `CupState` | `NO_CUP` | 杯子狀態 |
| `todayTotalMl` | float | 0.0 | 今日累計飲水量（ml） |
| `lastDrinkMl` | float | 0.0 | 上次飲水量（ml） |
| `drinkCountToday` | uint32 | 0 | 今日飲水次數 |
| `nextReminderSec` | uint32 | 0 | 下次提醒倒數（秒） |
| `webhookConfigured` | bool | false | Discord Webhook URL 已設定 |
| `webhookLastOk` | atomic\<bool\> | false | 最後一次 Webhook 發送成功 |
| `ipAddress` | `std::string` | `""` | 目前 IP 位址 |

---

## ConfigManager

**職責**：以 ESP-IDF NVS API 持久化 `AppConfig` 的所有欄位。命名空間：`water_config`。

**位置**：`lib/ConfigManager/`

| 方法 | 說明 |
|------|------|
| `load(AppConfig& cfg)` | 從 NVS 讀取設定，未設定欄位保持預設值 |
| `save(const AppConfig& cfg)` | 將所有欄位寫入 NVS |
| `saveCalibration(float factor, long offset)` | 僅更新校正係數與 tare 偏移 |
| `saveWifi(const std::string& ssid, const std::string& password)` | 僅更新 WiFi 憑證 |
| `clear()` | 清除整個命名空間 |

NVS key 對應見 [data-formats.md](data-formats.md#nvs-schema)。

所有 NVS 操作都使用 `StorageLock` 共用 mutex，避免多個 worker 同時進入 NVS。

---

## RuntimeCoordinator

**職責**：發布帶 sequence 的一致 `RuntimeSnapshot`，並以固定大小 Queue 傳遞
`ControlCommand` / `ControlResult`。HTTP timeout 不會留下 caller-owned pointer。
同步 result Queue 明確由單一 `DashboardServer` requester 使用。

**位置**：`lib/RuntimeCoordinator/`

---

## StorageLock

**職責**：提供全專案共用的 NVS mutex；Config、飲水計數器與每日結算使用相同鎖。

**位置**：`lib/StorageLock/`

---

## Hal

**職責**：提供 ESP-IDF runtime 共用的時間與等待 wrapper，避免各模組重複處理底層 API。

**位置**：`lib/Hal/`、`include/hal_*.h`

| 函式 | 實作 |
|------|------|
| `hal_micros()` / `hal_millis()` | 由 ESP-IDF `esp_timer_get_time()` 取得單調時間 |
| `hal_delay_ms(uint32_t milliseconds)` | 以 FreeRTOS `vTaskDelay()` 非阻塞等待 |
| `LOG_INFO` / `LOG_WARN` / `LOG_ERROR` / `LOG_DEBUG` | 對應 ESP-IDF `ESP_LOG*` |

---

## HttpAuth

**職責**：提供登入 session 所需的隨機 token、Cookie 解析、constant-time 比對與
PBKDF2-HMAC-SHA256 密碼雜湊／驗證。

**位置**：`lib/HttpAuth/`、`include/hydracup_auth.h`

密碼只以雜湊寫入 NVS；session token 與 CSRF token 僅存在 runtime memory。

---

## HttpServerSupport

**職責**：封裝 ESP-IDF `esp_http_server` 共用的 request body/header/IP 讀取、JSON／檔案
回應與延遲重啟工具。

**位置**：`lib/HttpServerSupport/`、`include/http_server_support.h`

---

## WiFiManager

**職責**：管理 STA 連線與 AP 啟動，向 `AppState` 回報連線狀態與 IP。

**位置**：`lib/WiFiManager/`

| 方法 | 說明 |
|------|------|
| `begin()` | 初始化 ESP-IDF event loop、netif、WiFi driver 與事件 handler |
| `connectSTA(const std::string& ssid, const std::string& password, uint32_t timeoutMs = 10000)` | 嘗試 STA 連線，帶超時（ms）；回傳是否成功 |
| `startAP(const std::string& ssid, const std::string& password)` | 啟動 SoftAP；回傳是否成功 |
| `loop()` | 由 `hydracup_service` task 呼叫；STA 斷線時觸發重連 |
| `isConnected()` | 回傳 STA 是否已連線 |
| `getIP()` | 回傳 STA IP 字串 |
| `getAPIP()` | 回傳 AP IP 字串（AP Mode 下使用） |

---

## ConfigPortal

**職責**：AP Mode 下的 HTTP 設定伺服器，提供 WiFi 設定頁面，接收並儲存憑證後觸發重啟。

**位置**：`lib/ConfigPortal/`

**端點**：`/`、`/api/status`、`/api/config`（POST）、`/api/wifi/scan`、`/api/reboot`

---

## DashboardServer

**職責**：Normal Mode 下的 HTTP 伺服器，提供靜態 Web UI 並實作完整 REST API。

**位置**：`lib/DashboardServer/`

| 方法 | 說明 |
|------|------|
| `begin(ScaleManager&, ConfigManager&, AppState&, AppConfig&, ...)` | 啟動 ESP-IDF HTTP server 並掛載所有路由 |
| `loop()` | 保留的空實作；request 由 `esp_http_server` task callback 處理 |

Dashboard 讀取 `RuntimeSnapshot`；tare、calibrate 與立即生效的 reminder/buzzer 設定會送出
typed control command，等待固定大小的 `ControlResult`。

API 完整文件見 [api.md](api.md)。

---

## ScaleManager

**職責**：驅動 HX711，維護 10 樣本的移動平均緩衝區，並判斷重量是否穩定。

**位置**：`lib/ScaleManager/`

| 方法 | 說明 |
|------|------|
| `init(float calibFactor, long tareOffset, float stableToleranceG, uint32_t stableDurationMs)` | 初始化 HX711 與穩定偵測參數 |
| `update()` | 每 100 ms 取樣一次，更新移動平均 |
| `isReady()` | HX711 是否成功初始化 |
| `isSamplesReady()` | 移動平均緩衝區是否已填滿 10 個樣本 |
| `isStable()` | 若重量在 ±`stableToleranceG` 內持續 `stableDurationMs` 則回傳 true |
| `getWeightGrams()` | 取得目前移動平均重量（g） |
| `getStableWeightGrams()` | 取得最後穩定重量（g） |
| `getRawAverage()` | 取得原始 ADC 均值（除錯用） |
| `tare()` / `startTare()` | 啟動非阻塞歸零狀態機 |
| `isTareRunning()` | tare 是否仍在收集樣本 |
| `takeTareResult(long&)` | 取得完成的 tare offset |
| `setCalibrationFactor(float factor)` | 直接設定校正係數 |
| `calibrateWithKnownWeight(float knownGrams)` | 計算並回傳新的 calibrationFactor |
| `getTareOffset()` | 取得目前 tare 偏移 |
| `getCalibrationFactor()` | 取得目前校正係數 |

**常數**：`HX711_SAMPLE_COUNT = 10`，`HX711_READ_INTERVAL_MS = 100`

---

## DrinkDetectorCore

**職責**：framework-independent 的 6 態飲水偵測核心。輸入重量、穩定狀態與時間，
透過 `DrinkDetectorEventSink` 輸出飲水/補水事件；`DrinkDetectorEventHandler`
則隔離計數器、持久化與通知效果，供 native 測試使用 fake ports。

**位置**：`lib/DrinkDetectorCore/`

## DrinkDetector

**職責**：ESP32 adapter，將 `ScaleManager`、`AppState`、NVS、提醒、蜂鳴器與通知
管道接到 `DrinkDetectorCore`；核心仍僅透過「杯子拿起後放下」路徑觸發飲水或補水事件。

**位置**：`lib/DrinkDetector/`

| 方法 | 說明 |
|------|------|
| `init(ScaleManager& scale, AppState& state, const AppConfig& cfg, ReminderManager& reminder, BuzzerController& buzzer)` | 初始化，注入依賴並從 NVS 還原當日計數 |
| `update()` | 由 `hydracup_control` 呼叫，推進狀態機 |
| `resetScaleBaseline()` | tare 完成後清除舊杯重基準，避免誤判事件 |
| `setDiscordNotifier(DiscordNotifier* dn)` | 注入 DiscordNotifier 依賴 |
| `setEventLogger(EventLogger* el)` | 注入 EventLogger 依賴 |
| `setTimeManager(TimeManager* tm)` | 注入 TimeManager 依賴 |
| `setCounterPersistence(DrinkCounterPersistence* store)` | 替換每日計數器持久化 port；預設使用 ESP-IDF NVS counter store |
| `setMqttPublisher(MqttPublisher* value)` | 注入 MqttPublisher 依賴，飲水/補水事件同時發布 MQTT 狀態 |
| `setCloudSyncClient(CloudSyncClient* value)` | 注入 CloudSyncClient 依賴，飲水/補水事件排入雲端 outbox |
| `getCupState()` | 取得目前 `CupState` |
| `getTodayTotalMl()` | 取得今日累計飲水量（ml） |
| `getLastDrinkMl()` | 取得上次飲水量（ml） |
| `getDrinkCountToday()` | 取得今日飲水次數 |
| `resetDailyCounters()` | 重置計數器（DailySummaryManager 午夜呼叫） |

**持久化**：NVS 命名空間 `drink_ctr`；日期變更時自動重置並聚合統計。狀態機邏輯見 [architecture.md](architecture.md#飲水偵測狀態機)。
一般 counter snapshot 由單一 worker 合併儲存；pending/completed version 提供 DailySummary
使用的非阻塞 persistence barrier。Restore worker 只讀取 POD，最後由 `hydracup_control` 套用。

---

## ReminderCore

**職責**：framework-independent 的提醒狀態機（`WAITING_FOR_CUP` / `COUNTING` /
`PAUSED_CUP_AWAY` / `ALERTED` / `SNOOZED` / `PAUSED_TODAY` / `DISABLED`），只依賴傳入的
`nowMs` 與杯況，不接觸硬體或 NVS，供 native 測試使用。

**位置**：`lib/ReminderCore/`

| 方法 | 說明 |
|------|------|
| `init(uint32_t intervalMs, bool enabled, uint32_t nowMs = 0)` | 設定提醒間隔與啟用狀態 |
| `update(uint32_t nowMs, bool cupStable)` | 依目前時間與杯況推進狀態機 |
| `onDrinkConfirmed(uint32_t nowMs, bool cupStable)` | 確認飲水後重新開始倒數 |
| `setEnabled(bool enabled, uint32_t nowMs)` | 啟用/停用提醒 |
| `setIntervalMs(uint32_t intervalMs, uint32_t nowMs, bool cupStable)` | 動態更新提醒間隔 |
| `snooze(uint32_t durationMs, uint32_t nowMs, bool cupStable)` | 稍後提醒，暫緩指定時長 |
| `setPausedToday(bool paused, uint32_t nowMs, bool cupStable)` | 今日暫停/恢復提醒 |
| `state()` | 取得目前 `ReminderState` |
| `remainingMs(uint32_t nowMs)` | 取得剩餘倒數（ms） |
| `consumeAlertStarted()` | 取出並清除「本次剛進入 alerted」旗標，供蜂鳴觸發使用 |
| `stateName(ReminderState state)`（static） | 狀態列舉轉字串，供除錯/日誌使用 |

---

## ReminderManager

**職責**：ESP32 adapter，將 `ReminderCore` 接到 `AppState` 與 `BuzzerController`；只累積
水杯穩定放置的主動時間，杯子拿走時暫停，放回後續算剩餘時間。到期後維持 alerted 狀態，
只有有效喝水事件才重新計時；補水或無效重量變化不會重置。

**位置**：`lib/ReminderManager/`

| 方法 | 說明 |
|------|------|
| `init(uint32_t intervalMin, bool enabled)` | 設定提醒間隔（分鐘）與啟用狀態 |
| `update()` | 由 `hydracup_control` 呼叫，驅動提醒計時器 |
| `onDrinkConfirmed()` | 確認有效喝水後重新開始提醒週期 |
| `setBuzzer(BuzzerController* buz)` | 注入蜂鳴器依賴 |
| `setAppState(AppState* state)` | 注入 AppState 依賴 |
| `setEnabled(bool en)` | 啟用/停用提醒 |
| `setIntervalMin(uint32_t min)` | 動態更新提醒間隔 |
| `setAlertTimeoutSec(uint32_t sec)` | 動態更新提醒持續時間 |
| `getNextReminderSec()` | 取得下次提醒倒數（秒） |

提醒蜂鳴使用 `BeepPattern::REMINDER`，`_alertTimeoutMs` 後只停止聲音，狀態仍維持 alerted，直到有效喝水、稍後提醒或暫停。`BEEP_CYCLE_GAP_MS = 800` 為蜂鳴循環間隔。

---

## BuzzerController

**職責**：LEDC PWM 非阻塞蜂鳴佇列，支援最多 6 個 BeepStep 的組合序列。

**位置**：`lib/BuzzerController/`

| 方法 | 說明 |
|------|------|
| `init(uint32_t freqHz, uint8_t volumePct)` | 初始化 LEDC，GPIO 18 |
| `play(BeepPattern pattern)` | 播放預設模式 |
| `update()` | 非阻塞推進蜂鳴佇列 |
| `stop()` | 立即停止 |
| `setFrequency(uint32_t hz)` | 設定基礎頻率 |
| `setVolume(uint8_t pct)` | 設定音量（0–100%） |
| `setDuration(uint32_t ms)` | 設定基礎時長 |
| `isPlaying()` | 是否正在播放 |

**BeepPattern 列表**

| 模式 | 說明 |
|------|------|
| `BOOT_OK` | 開機成功音 |
| `AP_MODE` | AP Mode 啟動提示 |
| `WIFI_CONNECTED` | WiFi 連線成功 |
| `DRINK` | 飲水確認音 |
| `REMINDER` | 喝水提醒音 |
| `ERROR_BEEP` | 錯誤提示音 |
| `CALIBRATION_OK` | 校正完成音 |

---

## DisplayManager

**職責**：SSD1306 OLED（128×32）輪播兩個頁面，60 秒無操作後自動睡眠。

**位置**：`lib/DisplayManager/`

| 方法 | 說明 |
|------|------|
| `init()` | 初始化 ESP-IDF I2C 與 SSD1306；回傳是否成功 |
| `showBootScreen()` | 顯示開機畫面 |
| `showError(const char* msg)` | 顯示錯誤訊息 |
| `showWifiConnecting(const std::string& ssid)` | 顯示 WiFi 連線中畫面 |
| `showAPMode(const std::string& apSsid, const std::string& apPassword, const std::string& ip)` | 顯示 AP Mode 資訊 |
| `showNormalMode(float weightG, bool stable, float todayMl, uint32_t goalMl, uint32_t drinkCount, float lastDrinkMl, uint32_t nextRemSec, bool wifiOk, const std::string& ip, bool ntpSynced)` | 更新 Normal Mode 顯示資料 |
| `wake()` | 喚醒螢幕（重置睡眠計時器） |
| `sleep()` | 立即關閉螢幕 |
| `update()` | 由 `hydracup_control` 呼叫，驅動頁面切換與睡眠邏輯 |
| `isAvailable()` | 回傳 OLED 是否正常初始化 |

**頁面內容**

| 頁 | 顯示內容 |
|----|---------|
| 0 | 目前秤重（g）、IP 位址 |
| 1 | 今日飲水進度（ml）、飲水次數、上次飲水量、下次提醒倒數 |

頁面每 4 秒（`PAGE_INTERVAL_MS`）切換一次；60 秒（`SCREEN_ON_DURATION_MS`）無操作後螢幕自動關閉。
文字由內建 5×7 glyph table 繪製至 128×32 framebuffer；I2C 使用 ESP-IDF
`driver/i2c_master.h` master bus/device API，保留 400 kHz 與內部 pull-up 設定。

---

## DiscordNotifier

**職責**：以單一持久 FreeRTOS worker 非同步發送 HTTPS POST。drink/summary 使用高優先
Queue；online 狀態使用可合併的低優先 Queue，不會為每次 POST 配置新 task stack。

**位置**：`lib/DiscordNotifier/`

| 方法 | 說明 |
|------|------|
| `init(AppState& state, const AppConfig& cfg)` | 初始化，設定 AppState 與 AppConfig 引用，檢查 Webhook URL 是否已設定 |
| `notifyOnline(const std::string& ipAddress)` | 裝置上線通知（含 IP） |
| `notifyDrink(float amountMl, float totalMl, uint32_t drinkCount)` | 飲水事件通知（含飲水量、今日總量、次數） |
| `notifyDailySummary(float totalMl, uint32_t drinkCount, const std::string& dateStr)` | 每日摘要通知（回傳是否排程成功） |
| `update()` | 空實作；通知由持久 FreeRTOS worker 處理 |

**安全**：Web UI 回應中，Webhook URL 末尾以 `****` 遮罩。`POST /api/config` 時若 URL 含 `****` 則略過更新，防止誤覆蓋 token。

---

## MqttPublisher

**職責**：使用 ESP-IDF `esp_mqtt_client` 發布目前飲水進度、heartbeat 與事件狀態。
MQTT client 由 ESP-IDF 負責重連；payload 先進入固定大小 queue，再由持久 FreeRTOS worker
呼叫 publish，避免控制 task 直接執行網路操作。

**位置**：`lib/MqttPublisher/`

| 方法 | 說明 |
|------|------|
| `init(AppState& state, const AppConfig& cfg)` | 依設定建立 ESP-IDF MQTT client 與 publish worker |
| `setTimeManager(TimeManager* tm)` | 注入時間來源，讓 payload 可帶 device time |
| `setDailyGoal(uint32_t dailyGoalMl)` | 更新 MQTT payload 使用的每日目標 |
| `loop(float todayTotalMl)` | 由 `hydracup_service` task 呼叫，依 heartbeat 間隔排程狀態發布 |
| `publishStatus(float currentMl, const char* event)` | 將狀態 payload 送入 publish queue |

主要 topic 為 `hydracup/status`；availability 使用 `hydracup/availability`，並以 retained
訊息發布 online／offline 狀態。

---

## CloudSyncClient

**職責**：以持久 FreeRTOS worker 透過 HTTPS 將已確認的飲水／補水事件送往獨立的 HydraCup
Service（LINE／LIFF 前端），並接收 server 下發的 command（如調整目標、暫停提醒）。事件先
寫入 LittleFS durable outbox，ACK 後才移除；outbox 不可用時退回 8 筆 NVS emergency overflow。
同時負責裝置與 WebUI 的配對（產生 8 碼、10 分鐘有效的配對碼）與可跨重啟續傳的歷史補傳。

**位置**：`lib/CloudSyncClient/`

| 方法 | 說明 |
|------|------|
| `init(AppState&, AppConfig&, ConfigManager&, EventLogger&, bool logFsOk)` | 初始化 worker task、mutex 與 NVS 狀態還原 |
| `updateStatus(const CloudDeviceStatus& status)` | 更新下一次同步要送出的裝置狀態快照 |
| `enqueueDrink(...)` / `enqueueRefill(...)` | 將飲水／補水事件排入 durable outbox |
| `receiveCommand(CloudCommand& command)` | 取出一筆待處理的 server command |
| `acknowledgeCommand(...)` | 回報 command 套用結果（ACK） |
| `persistSettings(const CloudAppliedSettings&)` | 持久化 command 套用後的設定 |
| `configure(const AppConfig& config)` | 設定變更時重新載入連線參數 |
| `setConnectivity(bool connected)` | 由 WiFiManager 更新連線狀態 |
| `isConfigured()` | 是否已設定 `cloudEnabled` + `cloudBaseUrl` |
| `lastSyncOk()` / `lastSyncAgeSec()` / `lastHttpStatus()` | 最近一次同步結果 |
| `pendingEvents()` / `droppedEvents()` | 待送事件數／因儲存失敗丟棄的事件數 |
| `pairingCode()` | 取得目前顯示中的 WebUI 配對碼（未綁定時有效） |
| `tokenHash()` | 取得 device token 的 SHA-256（供 WebUI 顯示，不外流 raw token） |
| `requestHistoryBackfill()` | 啟動／繼續歷史補傳背景工作 |
| `historyBackfillRunning()` / `historyBackfillState()` | 查詢補傳進度（`idle`/`queued`/`uploading`/`retrying`/`complete`） |
| `historyBackfillUploadedDays()` / `historyBackfillHttpStatus()` | 補傳統計與最近一次 HTTP status |

**持久化**：NVS 命名空間 `cloud_sync`；outbox 存於 `/logfs/cloud/outbox.jsonl`。背景 worker
每 15 秒同步一次，新事件或 command ACK 會要求提早同步。完整協定與資料格式見
[data-formats.md](data-formats.md#命名空間cloud_sync) 與
[architecture.md](architecture.md)。

---

## OtaUpdater

**職責**：從 GitHub Releases 檢查版本並以 `esp_https_ota` 寫入備用 app slot。

**位置**：`lib/OtaUpdater/`

| 方法 | 說明 |
|------|------|
| `init(AppState& state, RuntimeCoordinator& runtime)` | 建立 `ota_worker` task 與同步物件。只在 Normal Mode 呼叫 |
| `requestCheck()` / `requestUpdate()` | 交給 worker 執行，回傳 `OtaRequestResult`（`ACCEPTED` / `BUSY` / `NO_UPDATE_AVAILABLE` / `INSUFFICIENT_MEMORY` / `OFFLINE`） |
| `snapshot()` | 以 mutex 一次原子取得 `OtaStatus`，供 `/api/ota/status` 序列化 |

worker task 參數：static stack **10,240 bytes**（不是照抄 paper-frame 的 64 KB——ESP32 classic
無 PSRAM，且既有 `cloud_sync` task 以同樣大小跑完整 mbedtls TLS 已穩定）、優先權 **3**
（低於 httpd 的 5，下載期間狀態查詢仍即時）、pin **core 0**、`xTaskCreateStaticPinnedToCore`
（OTA 期間 heap 最緊，不在此時 malloc）。重入以 `std::atomic<bool>` compare-exchange 擋住。

版本檢查讀 `version.txt` 固定資產而非 `api.github.com`：後者未認證時限 60 req/hr/IP，
家用 NAT 下多台裝置會撞牆，且需要 8 KB 靜態 buffer 解析 JSON。

**版本以映像本身為準**：manifest 與韌體資產是對同一個可變的 `latest` 指標發出的兩次請求，
之間可能不一致。因此下載開始後會先用 `esp_https_ota_get_img_desc()` 讀 app descriptor，
必須同時滿足「等於檢查時公告的版本」與「嚴格大於目前執行版本」才繼續寫入，否則 abort。
TLS 與 image header 只證明完整性，不證明身分。

這仰賴 app descriptor 帶有可比對的版本字串：專案根目錄的 `version.txt` 是 ESP-IDF 的
`PROJECT_VER` 來源（優先於 `git describe`），release workflow 直接把同一個檔案當成 manifest
資產發佈，所以 manifest 與映像描述子由建置本身保證一致。`include/version.h` 則是韌體回報
的版本，CI 會檢查兩者與 git tag 三方一致。

**網頁資源更新（v0.7.0 起）**：同一個更新動作在韌體寫入成功後，會用 release 的 `SHA256SUMS`
比對 `hydracup-esp32dev-littlefs.bin` 的雜湊與 NVS（`ota` / `webfs_sha`）記錄的已安裝值，
不同才卸載 `/webfs`、抹除分割區、邊下載邊以 4 KB 寫入並累算 SHA-256，寫完比對相符才記錄新雜湊。

webfs 的下載必須**自行跟隨轉址**：`esp_http_client` 只在 `esp_http_client_perform()` 內處理
301/302，而這裡走的是可邊下載邊寫入的 `open()`／`fetch_headers()`／`read()` 串流流程，
GitHub 的 302 會原封不動回傳。韌體那半不受影響，因為 `esp_https_ota` 內部走會處理轉址的路徑。

webfs 沒有 A/B 備援也放不進 RAM，寫入是就地覆蓋，中途失敗即損毀，需 USB `uploadfs` 復原——
這是明確接受的取捨。順序不可對調（先 webfs 後韌體會留下「網頁比韌體新」的組合），且韌體一旦
寫入成功就一定重新開機，即使 webfs 失敗。不改用「直接雜湊分割區」判斷是否需要更新，因為
LittleFS 執行期間會改寫 metadata，實際位元組會與發佈映像產生落差。

**webfs OTA 的三個缺陷（v0.7.0–v0.7.7）**：這條路徑從加入到真正可用之間修了三次，而且只能
一層一層剝——每一層都被前一層擋住，前一層沒修好就看不見下一層：

| 缺陷 | 修正於 | 症狀 |
|---|---|---|
| 串流路徑不跟隨 302 轉址 | v0.7.2 | 下載從未開始。`esp_http_client` 只在 `esp_http_client_perform()` 內處理轉址，而邊下載邊寫必須用 `open()`／`fetch_headers()`／`read()`，那條路徑會把 GitHub 的 302 原樣回傳。實測需要**兩層**轉址 |
| 寫入前先抹除整片分割區 | v0.7.4 | 抹除 384 KB 需數秒且反覆停用 flash cache，而 lwIP 執行於 flash——剛建立的 TLS 連線在這段期間無人服務，抹完回頭讀已全部逾時。分割區被抹空卻零寫入 |
| 緩衝區配置在 IRAM | **v0.7.7** | **真正的主因。**`MALLOC_CAP_INTERNAL` 只保證「非 PSRAM、cache 關閉時仍可用」，IRAM 完全符合卻只允許 32-bit 對齊存取，第一筆資料 `memcpy` 進去就 `LoadStoreError` panic |

panic 發生在 `esp_https_ota_finish()` 之後，開機分割區已切換，因此韌體照常更新、從外部看就是
「韌體燒完就重開」。診斷靠的是 serial 擷取到的暫存器 dump：`EXCVADDR` 落在 IRAM、長度 `0x1000`
正是 `OTA_WEBFS_CHUNK`、`PC` 在 ROM memcpy。

v0.7.6 曾推測為 OTA task stack 不足而由 10 KB 提高到 16 KB，**那不是原因**——修好之後的 log
顯示 `stack_free=11178`，16 KB 還剩 11 KB。該值保留為餘裕。

姊妹專案 esp32-paper-frame **沒有 webfs OTA**（`components/pf_ota/ota_worker_esp_idf.cpp` 註明
`webfs/imagefs are never touched here`），其網頁資源僅能以 esptool 手動燒錄。上述三個缺陷都是
本專案新增此功能後才出現的，沒有既有實作可對照。

**開機確認（獨立於本類別）**：`ota_boot_check()` / `ota_mark_app_valid_if_due(bool)` 是自由
函式，因為未設定 WiFi 的裝置走 AP Mode、根本不會建立 `OtaUpdater`。若把確認綁在它身上
（或綁在連線狀態上），那些裝置每次開機都會在 30 秒後被 bootloader 回滾。確認條件只有
兩項：uptime 滿 `OTA_MARK_VALID_DELAY_MS`，且控制任務心跳正常。

**併發降載**：更新期間 `AppState::otaInProgress` 為 true，各模組自行輪詢降載——控制任務
跳過 `drinkDetector.update()`（保留 `scaleManager` 讀取，維持重量顯示）、`cloud_sync` 與
`discord_worker` 暫停（各自的 TLS session 約 40 KB heap）、MQTT 心跳暫停。`esp_ota_write()`
期間兩顆 core 的 flash cache 會被停用，HX711 的 bit-bang 讀值會失真，寧可漏記也不要記入
假事件。

---

## EventLogger

**職責**：將每次飲水事件以 JSONL 格式追加至 logfs 分割區，依月份分檔案。

**位置**：`lib/EventLogger/`

| 方法 | 說明 |
|------|------|
| `init(bool fsOk)` | 初始化 logfs 狀態、檔案 mutex、queue 與 worker |
| `logDrink(const std::string& ts, float amountMl, float totalMl, TimeManager* tm)` | 將飲水記錄送入非同步 log queue |

日誌格式與路徑規則見 [data-formats.md](data-formats.md)。

---

## HistoryMaintenance

**職責**：提供「清除飲水紀錄」的開機時清除流程。刻意延後到下次開機才執行——執行中清除
需要對抗每一個仍在寫入待清除資料的來源（EventLogger 佇列、計數器儲存、NVS restore、Cloud
sync 批次），而開機當下這些都還不存在，清除因此是一條沒有併發的直線。不是 class，是自由函式。

**位置**：`lib/HistoryMaintenance/`

| 函式 | 說明 |
|------|------|
| `history_request_clear()` | 記錄清除請求，供下次開機執行；無法寫入時回傳 false |
| `history_apply_pending_clear()` | 開機時呼叫一次；有待清除請求才會格式化 `logfs` 並歸零計數器，執行順序為 NVS 計數先、logfs 格式化後 |

完整流程與為何延後到開機見 [api.md](api.md#post-apilogsclear) 的
「為什麼在開機時清除」一節。

---

## TimeManager

**職責**：透過 ESP-IDF `esp_sntp_*` API 進行 NTP 時間同步與時戳產生，每 12 小時重新同步
防止漂移。未同步時以 `hal_millis()` 回退。

**位置**：`lib/TimeManager/`

| 方法 | 說明 |
|------|------|
| `init(const AppConfig& cfg)` | 設定 NTP 伺服器與時區偏移，開始同步 |
| `update()` | 每 12 小時（`RESYNC_INTERVAL_MS`）重新同步 NTP |
| `isSynced()` | 是否已完成 NTP 同步 |
| `getLocalTm(struct tm& t)` | 取得本地時間結構（失敗回傳 false） |
| `getISOTimestamp()` | 取得 ISO-8601 時間戳（含時區偏移）；未同步時回傳 `"boot+<ms>ms"` |
| `getYearMonth()` | 取得 `"YYYY-MM"` 格式字串（用於日誌路徑）；未同步時回傳 `"unsynced"` |
| `getDateString()` | 取得 `"YYYY-MM-DD"` 格式字串；未同步時回傳空字串 |

時區偏移由 `timezoneOffsetSec`（預設 +28800，即 UTC+8）與 `daylightOffsetSec`（預設 0）組合而成。

---

## DailySummaryManager

**職責**：偵測每日午夜（00:00）時刻，呼叫 `DrinkDetector.resetDailyCounters()` 並透過 `DiscordNotifier` 發送當日總結。

**位置**：`lib/DailySummaryManager/`

| 方法 | 說明 |
|------|------|
| `init(DiscordNotifier& discord, DrinkDetector& detector, TimeManager& time, const AppConfig& cfg)` | 初始化四個依賴模組 |
| `update()` | 由 `hydracup_control` 呼叫，以非阻塞 settlement stages 推進每日摘要 |

午夜摘要包含：當日總飲水量、飲水次數、相對每日目標的達成率。
