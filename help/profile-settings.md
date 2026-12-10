---
title: 設定輪廓設定
description: 瞭解如何在Adobe Marketo Qualifier設定檔設定中設定您的電子郵件連線、簽名和行事曆可用性。
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/YsrBduYA7jKhgxttexqMBBpgDIq23s6wUb4Wp6y6h3g'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: f8c781b4-253f-436e-b9f1-a71172814e41
    internal-label: Profile Settings
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
source-git-commit: 92d32a16dfd0db17d152b5c50deea23c08e0c55f
workflow-type: tm+mt
source-wordcount: '475'
ht-degree: 2%
---

# 輪廓設定

在左側導覽列中，展開&#x200B;**[!UICONTROL 設定]**&#x200B;並選取&#x200B;**[!UICONTROL 設定檔設定]**。 使用這些設定來管理您的個人詳細資料、電子郵件連線、行事曆和聊天可用性。

![包含電子郵件連線和簽名設定的設定檔設定登陸頁面](assets/profile-settings-default.png){width="800" zoomable="yes"}

## 電子郵件設定

在&#x200B;**[!UICONTROL 電子郵件設定]**&#x200B;索引標籤中，設定您的電子郵件連線。

* **[!UICONTROL 電子郵件連線]** — Select Microsoft Outlook或Google，並依照登入程式進行。 如需您核准的存取許可權和系統管理員核准路徑，請參閱[連線Outlook](integrations.md#connect-outlook) （如果需要）。
* **[!UICONTROL 電子郵件簽章]** — 新增或更新產生之電子郵件中所使用的簽章。

### 電子郵件草擬內容

![電子郵件內容](assets/profile-email-instructions.png)

若要一致地設定電子郵件語調、結構和樣式，請開啟[設定檔設定]中的&#x200B;**[!UICONTROL 電子郵件指示]**&#x200B;索引標籤。 您也可以在傳出工作流程的接觸點序列上方選取&#x200B;**[!UICONTROL 自訂書寫樣式]**，即可存取設定檔設定。

在&#x200B;**[!UICONTROL 電子郵件指示]**&#x200B;區域，以純Markdown撰寫您的內容。
使用它來定義：

* 音調和聲音
* 結構和長度
* Personalization與問候語規則
* 主旨列樣式
* 如何使用參與訊號
* 量度、證據和客戶故事的框架方式

依預設，草稿使用自訂前後關聯，因此您現有的草稿在加入您自己的前後關聯之前不會變更。

## 行事曆設定

連線行事曆會在[!DNL Adobe Marketo Qualifier]中設定您的個人預約頁面和預約連結。 潛在客戶會在他們自己的時區看到您的開放時間。 Marketo Qualifier會將預訂連結新增至您的外聯電子郵件，因此您不需要建立或貼上排程URL。

在&#x200B;**[!UICONTROL 行事曆組態]**&#x200B;標籤上，連線行事曆並設定會議偏好設定。

* **[!UICONTROL 行事曆連線]**—Select **[!UICONTROL 連線至Outlook]**&#x200B;或&#x200B;**[!UICONTROL 連線至Google]**&#x200B;並依照登入程式進行。
* **[!UICONTROL 會議確認電子郵件]** — 定義潛在客戶在預約會議後所收到之確認電子郵件的主旨與內文。 若要將Teams連結新增至會議，請選取&#x200B;**[!UICONTROL 包含Microsoft Teams會議連結]**。
* **[!UICONTROL 偏好設定]** — 設定預設會議長度和會議之間的緩衝區。

開啟時間遵循您的[行事曆可用性](#calendar-availability)設定。 如需潛在客戶預訂體驗及預訂的記錄方式，請參閱[會議預訂](outbound-workflows.md#meeting-booking)。

如果您中斷行事曆的連線：

* 使用中的預訂連結停止運作。
* 預訂頁面會顯示暫時無法使用訊息。
* 當您重新連線時，您的設定會保留。

## 日曆可用性

您在Adobe Marketo Qualifier中的行事曆可用性是根據兩個輸入：

* 您連線的Outlook或Google行事曆
* **[!UICONTROL 行事曆可用性]**&#x200B;中的可用性與時間槽規則

Marketo Qualifier會從連線的行事曆讀取空閒/忙碌狀態，而非事件詳細資訊。 系統會將此狀態與您的規則結合，決定潛在客戶可以預約的時段。

您可以設定：

* 按星期幾的工作時數
* 每天多個區塊，例如，上午9:00至中午1:00至下午5:00。
* 您的時區
* 會議持續時間
* 在會議之前和之後緩衝
* 最低通知
* 預訂視窗

>[!MORELIKETHIS]
>
>* [傳出工作流程](outbound-workflows.md)
>* [整合](integrations.md)
>* [任務](tasks.md)
