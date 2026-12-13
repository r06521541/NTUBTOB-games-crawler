# NTUBTOB-games-crawler（已封存）

> **這個 repository 已停止維護，只保留作為歷史紀錄。**
>
> 爬蟲已經搬進 [NTUBTOB-management-system](https://github.com/r06521541/NTUBTOB-management-system)
> 的 `functions/game_crawl`（2026-12，PR #308）。請到那裡修改、測試和部署。

## 搬家後的差異

- 改成直接讀聯盟官網的賽程 JSON（`get_allschedule.php`），不再用 Selenium／headless Chrome。
- 依官網狀態代碼把比賽分成照常、延賽、未知三類。舊版會把延賽的比賽當成正常比賽。
- 部署目標仍是同一個 Cloud Function `game-crawl`，回應格式相容，另外多了 `league_status`、
  `league_status_code`、`league_comment` 三個欄位。

## 這裡的程式

- 這裡的 `main.py` 與線上部署過的版本不一致（這裡使用 `as_dict` 並回傳 JSON 字串，無法直接運作）。
  2024-04-25 部署的 revision 才是舊版的實際行為。
- 不要再從這個 repository 部署。
