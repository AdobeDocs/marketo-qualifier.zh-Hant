---
title: '[!DNL Adobe Marketo Qualifier] 發行說明'
description: 瞭解[!DNL Adobe Marketo Qualifier]的新增功能。
feature: Agentic AI, Sales Insights, Account Journeys
role: User
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 92d32a16dfd0db17d152b5c50deea23c08e0c55f
workflow-type: tm+mt
source-wordcount: '1228'
ht-degree: 8%
---
# [!DNL Adobe Marketo Qualifier] 發行說明

## 即將發行的版本

這些更新的發佈日期待定。

* 使用固定復本、AI編寫的區段或兩者，在新編輯器中編寫接觸點電子郵件。 使用CRM和Marketo權杖及遞補文字個人化主題和正文、插入您的預訂連結，並在新增潛在客戶之前預覽潛在客戶的電子郵件。 [了解更多](outbound-workflows.md#step-3-generate-and-review-touchpoints)。
* 在重新設計的「檢閱接觸點」頁面上檢閱草稿。 檢視哪些潛在客戶已通過所有檢查、被標籤為待稽核或無法產生，並比較五個品質檢查中的分數。 使用特定意見來修正草稿、在草稿適合寫入時略過檢閱，或為選取的潛在客戶重寫草稿。 [了解更多](outbound-workflows.md#review-and-refine-generated-emails)。
* 「外站工作流程」和「外站效能」中的「概述」索引標籤會在您自己的結果中開啟，並顯示相同篩選器和時間週期的相同「作用中」潛在客戶和會議預約編號。 清除篩選器以檢視整個組織。 依任何欄位對「對外績效」中的「促銷活動」表格進行排序。 [了解更多](performance.md#overview-tab)。

## 2026年11月發行版本

* 在潛在客戶清單中顯示每個潛在客戶連結連絡人的詳細資訊、依連絡人和帳戶欄位篩選潛在客戶，並使用連絡人和帳戶權杖個人化潛在客戶的電子郵件。 [了解更多](prospects.md#show-contact-details-in-the-leads-list)。
* 當您將Select潛在客戶新增至傳出工作流程或核准其電子郵件時，會大量新增這些潛在客戶。 使用Shift +按一下滑鼠左鍵可在新增潛在客戶時選取範圍。 [了解更多](outbound-workflows.md#step-5-add-prospects-and-start-email-generation)。
* 已預訂的會議、LinkedIn InMails和來自傳出工作流程的電話通話現在會顯示為[!DNL Marketo Engage]中的活動，因此行銷人員可以在智慧清單、觸發器和報告中使用它們。 [了解更多](integrations.md#configure-activity-sync-outbound-mapping)。
* 使用您自己的CRM帳戶欄位（包括自訂欄位和您組織的挑選清單值，例如「產業」）說明智慧型受眾(Beta)帳戶。 [了解更多](smart-audience.md#describe-and-preview-accounts)。
* 在「傳出效能」的「電子郵件」索引標籤中搜尋團隊成員，以快速找到代表的電子郵件結果。 [了解更多](performance.md#emails-tab)。
* 潛在客戶現在會在[!DNL Adobe Marketo Qualifier]中在您自己的預約頁面上預約會議，且您的Outlook或Google行事曆的開啟時間會顯示在他們的時區中。 您的預約連結會新增至您的外聯電子郵件中，每個預約都經過計算，包括來自轉寄電子郵件的預訂，而且預約的會議會列在一個位置。 [了解更多](outbound-workflows.md#meeting-booking)。
* 連結至其他記錄的CRM欄位，例如「擁有者」、「建立者」、「促銷活動」和「父帳戶」，現在會在潛在客戶清單、潛在客戶頁面及電子郵件個人化中顯示記錄名稱。 管理員可以將連結欄位和數字欄位設為可篩選欄位，這樣代表就可以依名稱篩選潛在客戶、依帳戶的連結記錄篩選聯絡人，以及依數字（例如「否」）篩選。 員工的。 [了解更多](prospects.md#filter-and-find-prospects)。
* 將&#x200B;**[!UICONTROL 傳送至Marketo Qualifier]**&#x200B;流程步驟新增至任何觸發程式或批次Smart Campaign，將銷售機會從[!DNL Marketo Engage]傳送至[!DNL Marketo Qualifier]，且沒有要設定的webhook或API認證。 系統會建議符合「傳出工作流程」的潛在客戶給其擁有者複查。 [了解更多](marketing-highlights-setup.md)。
* 以淺顯的語言描述您想要聯絡的人，並將其轉換為CRM銷售機會和聯絡人篩選器，在傳出工作流程定位中使用每個銷售機會和聯絡人篩選器，並在儲存之前預覽相符的潛在客戶。 [了解更多](outbound-workflows.md#step-2-configure-targeting-filters)。
* 在文字欄位（例如「職稱」和「電子郵件」）中一次篩選多個值的潛在客戶，每個篩選器最多可有五個值。 [了解更多](prospects.md#filter-and-find-prospects)。
* 直接從輸出工作流程檢閱、編輯和傳送潛在客戶回覆的AI草稿回覆，或拒絕不符合的草稿。 [了解更多](outbound-workflows.md#review-and-send-ai-draft-replies)。
* 在Salesforce或Microsoft Dynamics 365中安裝[!DNL Adobe Marketo Qualifier]，並從Salesforce清單檢視和記錄頁面將潛在客戶新增到傳出工作流程或Marketo行銷活動。 [了解更多](crm-plugin-setup.md)。
* Smart Audience (Beta)可讓您更快速上手：引導式逐步說明、建立對象時的快速新增選項、具有記錄計數的更清楚清單、保留在檢視中的帳戶欄，以及色碼分數。 [了解更多](smart-audience.md)。
* 透過Smart audience (Beta)尋找並優先處理正確的帳戶和銷售機會。 以簡單語言描述您想要的帳戶、新增CRM資料和成長訊號、檢閱已評分的銷售機會，並將其新增至傳出工作流程。 [了解更多](smart-audience.md)。
* 依帳戶欄位、連絡人和機會欄位篩選連絡人，以尋找合適的連絡人，並更精確地鎖定傳出工作流程。 [了解更多](prospects.md#filter-and-find-prospects)。
* 連絡人會顯示其相關聯的帳戶和擁有者名稱，而潛在客戶頁面現在會顯示90天的行銷活動，最長30天。 [了解更多](prospects.md#review-prospect-details)。

## 10-08-2026

此版本包括：

* 重複使用傳出工作流程，或變更執行中工作流程的接觸點，複製並編輯副本。 複製會以無潛在客戶的私人草稿開始，而原始工作流程則保持不變。 [了解更多](outbound-workflows.md#duplicate-an-outbound-workflow)。
* 以精簡版面配置輸出工作流程，並在目標、目標定位、接觸點和設定之間導覽。 [了解更多](outbound-workflows.md#create-an-outbound-workflow)。
* 系統會自動辨識電子郵件回覆中的清除選擇退出請求。 潛在客戶會標籤為選擇退出，並且不會傳送進一步的接觸點。 [了解更多](outbound-workflows.md#opt-out-requests-in-replies)。
* 以結合網頁研究和產品特定客戶案例研究的單一簡報，根據相關性和識別出的來源來排名談話要點，為會議做好準備。 [了解更多](prospects.md#generate-meeting-prep)。
* 產生的電子郵件會根據品質准則進行檢查，並在您檢閱前視需要重新寫入。 您仍然會在傳送每封電子郵件之前稽核、編輯和核准。 [了解更多](outbound-workflows.md#review-and-refine-generated-emails)。

## 09-22-2026

此版本包括：

* 在內嵌CRM外掛程式中檢視[!DNL Marketo Sales Insights]和代理程式資料，並將潛在客戶新增至[!DNL Marketo Qualifier]。 [了解更多](admin-settings.md#crm-mcp-and-the-embedded-plugin)。
* 使用Best Bets、我的觀察清單、網路活動、電子郵件參與和網路研討會活動來排定CRM銷售機會的優先順序。 [了解更多](admin-settings.md#prioritize-leads-in-the-crm-plugin)。
* 針對其[!DNL Marketo]活動符合輸出工作流程的目標定位條件的潛在客戶取得建議。 在註冊和外聯之前，所屬的代表會稽核和核准潛在客戶。 [了解更多](outbound-workflows.md#automatically-enroll-prospects-from-marketing-highlights)。
* 檢閱潛在客戶內容並匯出潛在客戶清單，以及在[!DNL Marketo Optimizer]個Prime和Ultimate執行個體上檢視AI人員摘要。 [了解更多](prospects.md#review-prospect-context-and-export-the-list)。
* 審查並核准從工作佇列產生的潛在客戶電子郵件，並在傳出工作流程期間以代理程式建議回覆。 [了解更多](tasks.md)。

## 09-08-2026

此版本包括：

* 在「設定檔」設定中設定一次您自己的電子郵件草擬樣式，每個產生的電子郵件都會依循該樣式。 [了解更多](profile-settings.md#email-drafting-context)。
* 在新的「會議研究」標籤中，從潛在客戶頁面產生目標型或自訂會議準備。 [了解更多](prospects.md#generate-meeting-prep)。
* 管理員可以將「輸出工作流程」指派給隊友，並將工作流程設定重設為預設值。 [了解更多](outbound-workflows.md#create-an-outbound-workflow)。
* 從CSV匯入潛在客戶時，請對應自訂欄位，並在產生的電子郵件中使用這些值。 [了解更多](prospects.md#build-your-prospect-list)。
* 產生的電子郵件會使用您匯入的任何其他潛在客戶資料，並且可以用潛在客戶的語言以原生方式撰寫。 [了解更多](outbound-workflows.md#step-5-add-prospects-and-start-email-generation)。
* 「出站績效」預設會顯示開啟率和點按率，在組織層次切換原始計數和潛在客戶總計。 [了解更多](performance.md)。
* 當潛在客戶在輸出工作流程中移動時，CRM同步規則會自動更新CRM狀態。 [了解更多](admin-settings.md#configure-crm-sync-rules)。
* 在您的[!DNL Marketo Qualifier]、CRM、[!DNL Marketo]和[!DNL Marketo Optimizer]資料中詢問AI Chat問題。 [了解更多](ai-assistant.md#ask-ai-chat-across-your-connected-data)。

## 08-17-2026

[!DNL Marketo Qualifier]現在可作為獨立應用程式使用。 它支援[!DNL Marketo Engage]和[!DNL Marketo Optimizer]。

此版本包括：

* 透過AI產生的活動摘要和訊號型評分，實現潛在客戶和帳戶優先順序。 [進一步瞭解](prospects.md#review-prospect-details)潛在客戶或[帳戶](accounts.md#account-insights)。
* 具有AI建議的步調和草擬電子郵件的目標導向傳出工作流程。 [了解更多](outbound-workflows.md)。
* 電話、LinkedIn InMails和電子郵件稽核的統一工作佇列。 [了解更多](tasks.md)。
* 透過行事曆整合自動預約會議。 [了解更多](outbound-workflows.md#meeting-booking)。
* 一個知識中心，可在您自己的行動手冊資料中將AI外聯活動納入基礎。 [了解更多](admin-settings.md#knowledge-center)。
* AI Chat會根據您的CRM、參與和知識中心資料提供自然語言問題。 [了解更多](ai-assistant.md)。
* 電子郵件和會議預約效能報表。 [了解更多](performance.md)。
* 在CRM或Outlook中存取的瀏覽器和電子郵件外掛程式。 [了解更多](admin-settings.md#crm-mcp-and-the-embedded-plugin)。
* 支援Salesforce和Microsoft Dynamics 365整合。 [了解更多](integrations.md)。
