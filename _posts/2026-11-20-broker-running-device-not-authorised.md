---
layout: post
title: "工業物聯網改版（六）：要讓設備改連新版，先查它在哪裡被拒絕"
date: 2026-11-20 10:20:00 +0800
categories: [技術筆記, IoT]
tags: [MQTT, Mosquitto, ACL, IoT Security, 故障排查]
---

有一台設備準備改連新版 MQTT Broker。

我先確認主機上的 Broker 服務仍在執行，但設備始終無法連線。查看 Broker Log 時，看到反覆出現的錯誤訊息：`not authorised`。

這比設備端單純回報連線失敗，多提供了一項可以追查的線索。我需要先確認這台設備實際連到哪個 Listener，以及 Broker 是在哪一個動作拒絕它。

## Broker 服務啟動了，不代表設備連得到

在盤點 MQTT 部署時，我們曾遇到 Listener 只綁定本機位址，也遇過服務沒有監聽預期 Port 的情況。

因此，我會將目前執行的 Process、Listener 綁定的位址、連接埠、防火牆與 Broker 設定一起確認。

主機自己可以連線，並不代表外部設備也能連到同一個 Listener。設備端還要確認實際使用的位址、Port、Client ID 與帳號設定，避免仍沿用舊版的連線資訊。

在這次案例裡，Broker 已經留下 `not authorised`，代表連線嘗試已經到達可以進行 MQTT 認證或授權判斷的階段。

這和沒有 Listener、TCP 尚未建立，或防火牆阻擋連線，是不同的問題。我會用相同的時間範圍比對設備端和 Broker 的紀錄，確認兩邊看到的是同一次嘗試。

## 登入成功之後，還需要確認 Topic 權限

調整相容設定後，設備已經可以使用指定帳號成功登入。

但 MQTT 的認證（Authentication）與授權（Authorization）仍需要分開看。

認證是確認這個 Client 是否可以建立 MQTT 連線；授權則需要依照帳號、Topic 與操作類型，判斷它是否可以發布或訂閱資料。

所以閱讀 `not authorised` 時，也需要確認錯誤發生在哪個動作。如果是在 CONNECT 階段，就先確認認證條件；如果設備已經連線，但在 PUBLISH 或 SUBSCRIBE 時被拒絕，就需要檢查該帳號與 Topic ACL 的對應關係。

同一個身分可以訂閱某個 Topic，也不代表它就能向該 Topic 發布訊息。[Eclipse Mosquitto 的 Listener 與權限設定說明](https://mosquitto.org/man/mosquitto-conf-5.html)

這次已有成功登入的 Log，但我還需要另外驗證允許的 Topic 能正常讀寫，以及不應該開放的操作會被拒絕，才能確認這台設備的權限設定符合切換需求。

## 是否需要維持多個 Broker Service？

盤點過程中，我另外提出一個架構問題。

既然使用的都是 Mosquitto，有沒有必要維持多個 Service？或者可以採用單一 Process，透過多個 Listener 提供不同設備使用？

整併 Service 可以讓設定與維運比較集中，但也會同時改變認證方式、權限隔離及故障影響範圍。現場設備是否能支援需要的連線方式，以及各 Listener 能否滿足原本的權限需求，都需要分別驗證。

這項架構調整目前還沒有定案。

至於這台設備，目前能確認的是它已經可以完成登入。接下來要繼續驗證 Topic 權限及實際資料傳輸。

我之後再處理類似的連線問題時，會先確認錯誤停在哪一層。Broker 沒有收到連線，與收到連線後拒絕登入，需要查的設定不同；登入成功後沒有資料，又要回到 Topic 和後續的業務處理流程。
