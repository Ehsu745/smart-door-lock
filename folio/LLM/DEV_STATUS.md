---
up: "[[LLM]]"
aliases: []
sticker: lucide//activity
---
> [!IMPORTANT]
> **LLM Instructions**: Each `/cmd-*` command is an agent skill (`LLM/skills/`); shared rules are in [[LLM_GUIDE]]. `/cmd-sync` keeps this list.

## 🚀 Today's Progress (2026-12-07)
> [!done]+ 5 items
> - [x] **繼電器改接 D8**：UNO 的 D7 排針斷在裡面；sketch 改 D8、Pi 上用 `arduino-cli` 燒錄，`test-arduino` 兩聲喀（`041f137`）
> - [x] **Pi 上可以直接燒 Arduino**：`arduino-cli` 裝在 `~/.local/bin`（含 AVR 核心），不用再把 UNO 接回 Mac
> - [x] **找到 Arduino 斷線的原因**：繼電器放開那一刻的干擾讓 Pi 關掉 USB 埠約 1 秒（`disabled by hub (EMI?)`），不是欠壓；鎖有接、沒加二極體
> - [x] **斷線不再讓開鎖失敗**：送指令遇到斷線 → 等 USB 回來 → 重連再送一次（`2c5c006`）。Pi 5 正式模式：開鎖、馬上上鎖、自動上鎖後再開都成功，沒有失敗通知（[[Test Queue]] I 全過）
> - [x] **私人檔案改用 Syncthing 同步**（11-26，另一個 session）：Mac ⇄ Win 點對點，只同步 `CLAUDE.local.md`、`folio/Journal`、`Claude outputs`（[[Repo 與私人資訊]]）

## 📅 Yesterday's Progress (2026-11-26)
> [!abstract]- 4 items
> - **Arduino USB 斷線後自動重連**：接住 `termios.error`，斷線回「連線中斷」並讓 watchdog 重連；`fix/arduino-eio` committed `3860008`，Mac 213 passed，Pi 測試待做
> - **LINE 額度查證**：廣播按人頭算（2 位好友 → 每次 2 則）；本月已用 23。測前看到的 178 是 10 分鐘快取的舊值
> - **指令小抄**：給自己用的 SSH → 啟動環境 → `run` 流程，放在 `Claude outputs/`（不進 git）
> - **Pi 4 退出本專案**：維護筆記與待辦移除；Pi 4 量過的數據留作歷史；速度實測待辦改成 Pi 5

---

## ⏳ Ongoing Progress
### 🍓 [PI] Pi 5 實機驗證
> [!todo]- 8 open
> - **v2.6～v2.10 已部署到 Pi 5（11-17），門口實測還沒做**（細項：[[Test Queue]] A～G）：
>     - [ ] **人臉 SFace**：等相機固定在門框；門口光線下本人距離分布、戴 / 不戴眼鏡、Pi 5 速度（Group A）
>     - [ ] **回報誤認**：margin 3 / floor 35 用門口資料驗證（Group B）
>     - [ ] **手勢綁定**：eric、jenny 都還沒綁；Pi 上實測、iPhone / LINE 內建瀏覽器滾輪手感（Group C）
>     - [ ] **check-face / 補拍**：相機裝好就跑（Group D）
>     - [/] **對講機**：硬體通了，iPhone 聆聽 / 說話 / 兩顆喇叭都測過；剩門口 1 m 收音、重插後自動音量（Group E、G）
>     - [ ] **正式模式**：systemd、網頁刪除成員耗時、LINE 真實發送（Group F）；Arduino 已通（F1）。Pi 的 `SIM_ARDUINO=0`（11-25），`run` 會動到真的繼電器，要模擬加 `--sim`
>     - [>] **Arduino USB 斷線**：原因是繼電器 EMI；軟體重連再送已在 Pi 5 正式模式測過（[[Test Queue]] I 全過）。`fix/arduino-eio` 等 demo 後 push、開 PR
>     - [x] **按住說話 + HTTPS + 省電（v2.11）**：PR #6 merged `5e1a57c`（11-23），Group H 全部通過、已歸檔
> - [x] **成員權限**：Pi 上 jenny 是 master、eric 是 guest，使用者確認維持不變（11-17）
> - [?] **kiwi 沒登錄成功？**：Pi 上 `faces/` 有 60 張 kiwi（11-20 14:10 拍），但 `id_map.txt` 只有 eric、jenny；還沒 train 或登錄失敗，待查

---
### 🔩 [HW] 硬體
> [!todo]- 3 open
> - [x] **Arduino 連上了（11-20）**：重新插好後 Pi 5 認得 UNO（`/dev/ttyACM0`、9600），`serial_diag.py`、`test-arduino` 都通過；步驟寫進 `指令速查.md`。裝門鎖前照用 `--sim`
> - [x] **Pi 5 風扇接觸不良（11-20）**：系統要全速但 0 RPM、84°C 降頻 → 喬好排線約 10,000 RPM
> - [ ] **鎖兩端加 1N4007 二極體**：demo 後再加，消掉繼電器放開時讓 USB 斷線的干擾；也可試 Arduino 換 USB 埠、短 USB 線
> - [ ] **鎖的種類**：fail-secure / fail-safe、繼電器 NO / NC 還沒確認，三用電表量 COM / NO / NC（[[提高可靠度]]）
> - [x] **Pi 5 風扇與電源（11-25）**：設定正常（50°C 才轉）；滿載 150 秒 5.1 V 不掉、最高 67.5°C；系統紀錄改存 SD 卡
> - [ ] **喇叭**：品牌型號與阻抗（4 Ω / 8 Ω）看背面標示（[[對講機]]）

---
### 🧭 [PLAN] 規劃（[[Plan]]）
> [!todo]- 5 open
> - [/] **辨識模型比較 SFace vs ArcFace**：`speed`、`extract` 完成，`report` 還沒跑；暫緩，先做對講機（[[辨識模型比較]]）
> - [ ] **可靠度第一優先**：控制器裝門內、門磁、連續失敗鎖定、用實測資料定門檻（[[提高可靠度]]）
> - [ ] **活體偵測**：先做軟體（防偽模型、眨眼），用攻擊測試數據決定要不要買 ToF / IR（[[提高可靠度]]）
> - [ ] **對講機階段 3：門鈴**（[[對講機]]）
> - [x] **對講機階段 4：手機對門口講話**：v2.11 Pi 5 + iPhone 測過（自簽憑證、按住說話），PR #6 已合併（[[Test Queue Archive]] H）
> - [/] **軟體移動偵測 + 效能量測**：省電模式做完（v2.11 已合併）：沒人時 358% → 約 40% CPU、82°C → 57°C；門口有人走動時的恢復速度還沒實測

---
### 🧹 [MISC] 雜項
> [!todo]- 3 open
> - [?] **刪 `~/FCU/CE_2026/AI_smartlock_playground/bench_input.tgz` 和 `ref_cloud_gesture_binding/`**：已用完，刪之前問使用者
> - [ ] **PIN 改 6 位**：`python app.py set-pin`（Pi 上還是預設值）
> - [ ] **LINE 改用 push**：設 `LINE_USER_ID`；broadcast 按好友數扣（現在 2 人，每次 2 則），而且加好友的人都會收到

---
## 🏁 Last Progress
History: `LLM/PROGRESS_ARCHIVE.md` (feature `archive`), or the vault's git history.
