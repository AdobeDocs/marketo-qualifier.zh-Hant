---
title: '[!DNL Adobe Marketo Qualifier]中的潛在客戶'
description: 瞭解如何在[!DNL Adobe Marketo Qualifier]中從CRM、匯入和手動新增來源、篩選潛在客戶以及檢閱潛在客戶詳細資訊，建立您的潛在客戶清單。
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/zf2H5rq1JlIT26LqLPMrm2Mq3tSIrLOiTEw6BXb1w2U'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: da87d43a-78d4-4b1e-bb4a-743cbd343472
    internal-label: Prospects
subfeature_v2:
  - id: 6aa13f53-6e49-5228-b98a-64c9ebe5af74
    internal-label: Contacts
  - id: 4143255e-1853-5eb6-a189-dece7126669f
    internal-label: Leads
  - id: 78e1f6f5-7122-5e4d-81c3-d3a90e954414
    internal-label: People lists
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: d869dc2cd17714a4ce23c39c625cb70dbbe00036
workflow-type: tm+mt
source-wordcount: '1339'
ht-degree: 0%
---

# 潛在客戶

若要檢視您可以存取的潛在客戶與聯絡人，請在左側導覽中選取&#x200B;**[!UICONTROL 潛在客戶]**。 使用清單來檢閱每個潛在客戶的狀態和最新活動。

![具有Leads標籤、篩選器和潛在客戶資料表的潛在客戶登陸頁面](assets/prospects-default.png){width="800" zoomable="yes"}

連結至記錄的CRM欄位（例如擁有者、建立者、促銷活動或父帳戶）會顯示連結的記錄名稱。

* 在連線的CRM中指派給您的&#x200B;**[!UICONTROL 銷售機會]**&#x200B;銷售機會，包括每個銷售機會之連結連絡人的詳細資料（可用時）。
* 在連線的CRM中指派給您的&#x200B;**[!UICONTROL 連絡人]**&#x200B;連絡人，包括其關聯帳戶。 聯絡詳細資料也包含擁有者姓名。 這些詳細資料適用於Salesforce和Microsoft Dynamics 365。
* **[!UICONTROL 行銷重點專案]**&#x200B;由Marketo Engage觸發程式或批次智慧行銷活動傳送的潛在客戶，包括電子郵件開啟或點按等參與專案。
* **[!UICONTROL 人員清單]**&#x200B;您手動匯入或新增的潛在客戶。

## 在潛在客戶清單中顯示聯絡詳細資訊

**[!UICONTROL 銷售機會]**&#x200B;清單可連同銷售機會欄位一起顯示每個銷售機會連結連絡人的詳細資料。 這些詳細資訊包括連絡人姓名、電子郵件、職稱、電話、擁有者、建立與更新日期，以及您的管理員已對應的欄位。

1. 在&#x200B;**[!UICONTROL 銷售機會]**&#x200B;清單上，開啟&#x200B;**[!UICONTROL 檢視設定]**。
1. 顯示並重新排序您需要的連絡人資料行。
1. 若要將連絡人資料行加上色調，以便容易區別於潛在客戶資料行，請選取&#x200B;**[!UICONTROL 從[連絡人]反白資料行]**。

與潛在客戶資料行共用名稱的連絡人資料行會標示其來源，例如&#x200B;**[!UICONTROL 職稱（連絡人）]**。

連結的聯絡資料適用於Salesforce和Microsoft Dynamics 365。 在Salesforce中，聯絡詳細資料適用於已轉換為聯絡人的潛在客戶。

## 檢閱潛在客戶內容並匯出清單

潛在客戶清單會總結是否有其他內容可用於個人化外聯。 清單上方的摘要會顯示每個狀態的潛在客戶數量，而內容欄會顯示每個潛在客戶的狀態：

* **[!UICONTROL 已套用]**&#x200B;可用的內容已套用至潛在客戶。
* **[!UICONTROL 部分]**&#x200B;僅套用部分可用的內容。
* **[!UICONTROL 遺失]**&#x200B;沒有其他可用的內容。

若要將目前的潛在客戶清單下載為CSV檔案，請選取&#x200B;**[!UICONTROL 匯出CSV]**。

## 建立您的潛在客戶清單

潛在客戶清單結合來自多個來源的人員：

* **CRM潛在客戶**—[!DNL Adobe Marketo Qualifier]會自動匯入指派給連線使用者的潛在客戶與連絡人。 請參閱[整合](integrations.md)。
* **匯入的潛在客戶** — 從CSV檔案匯入的潛在客戶。
* **手動新增潛在客戶** — 在Marketo Qualifier中新增個別潛在客戶。

若要新增非來自您CRM的潛在客戶：

1. 在&#x200B;**[!UICONTROL 潛在客戶]**&#x200B;頁面上，選取&#x200B;**[!UICONTROL 人員清單]**。

   ![人員清單](assets/prospects-people-list.png){width="800" zoomable="yes"}

1. Select **[!UICONTROL +新增人員]**，然後選取&#x200B;**[!UICONTROL 匯入CSV]**&#x200B;或&#x200B;**[!UICONTROL 新增人員]**。

   * 若要匯入CSV，請上傳`firstname,email`格式的CSV。
     名字和電子郵件為必填。 姓氏為選用。 CSV範本不包含CRM銷售機會ID欄，但您可以在匯入之前將該欄及其值新增到檔案中。 如果匯入失敗，請檢閱錯誤訊息以尋找要更正的欄位或值，然後再次上傳檔案。
     對應自訂或其他CSV欄位，而不僅僅是標準欄位。 Marketo Qualifier會將這些值儲存給每個潛在客戶，並於稍後提供這些值，包括產生[電子郵件](outbound-workflows.md#step-5-add-prospects-and-start-email-generation)。
   * 若要手動新增人員，請在表單中輸入其詳細資料。

1. 選取「**[!UICONTROL 儲存]**」。

## 篩選和尋找潛在客戶

若要縮小清單範圍，請選取&#x200B;**[!UICONTROL 篩選器]**。 您可以依下列條件篩選：

* 傳出工作流程狀態
* 建立者
* 職稱
* 帳戶
* 來源
* 上次更新時間

在&#x200B;**[!UICONTROL 銷售機會]**&#x200B;和&#x200B;**[!UICONTROL 連絡人]**&#x200B;清單中，**[!UICONTROL 職稱]**&#x200B;和&#x200B;**[!UICONTROL 電子郵件]**&#x200B;等文字篩選器最多接受五個包含運運算元的值。 輸入值並按Enter鍵，然後新增下一個值。 結果包含符合任何值的潛在客戶。 例如，包含`manager`和`director`的職稱篩選器傳回職稱包含任一字的潛在客戶。 此篩選適用於Salesforce和Microsoft Dynamics 365，且相同的篩選可用於[輸出工作流程目標定位](outbound-workflows.md#step-2-configure-targeting-filters)。

管理員也可以將對應的CRM欄位設為篩選條件。 在&#x200B;**[!UICONTROL 管理設定]**&#x200B;中，針對使用者用來尋找潛在客戶的每個欄位開啟&#x200B;**[!UICONTROL 可篩選]**。 檢視[對應CRM欄位](integrations.md#map-crm-fields-inbound-mapping)。

支援的欄位包括連結至其他CRM記錄和編號欄位的欄位。 依紀錄名稱篩選連結的欄位，例如&#x200B;**[!UICONTROL 促銷活動]**&#x200B;包含`Webinar`或&#x200B;**[!UICONTROL 建立者]**&#x200B;為`Jane`。 使用數字欄位，例如&#x200B;**[!UICONTROL 否。 員工]**，依公司規模或其他計數來縮小潛在客戶。 將這些條件與其他CRM篩選器結合，或在[輸出工作流程目標定位](outbound-workflows.md#step-2-configure-targeting-filters)中使用這些條件。

在&#x200B;**[!UICONTROL 銷售機會]**&#x200B;清單上，您可以依銷售機會連結的聯絡人和帳戶的欄位進行篩選，並將它們與銷售機會篩選器結合。 您的管理員使用與&#x200B;**[!UICONTROL 連絡人]**&#x200B;清單相同的欄位對應，選擇可篩選的連絡人和帳戶欄位。

在&#x200B;**[!UICONTROL 我的商機聯絡人]**&#x200B;中，您也可以依相關商機的欄位來篩選聯絡人，例如階段、型別和結束日期。 商機欄位有標籤，例如&#x200B;**[!UICONTROL 階段（商機）]**，這會將商機欄位與聯絡人欄位區分開來。 您的管理員可控制哪些機會欄位可做為篩選器。

您也可以依相關帳戶的欄位來篩選連絡人，例如產業、地區或帳戶型別。 您的管理員會選擇可篩選的帳戶欄位。 結合帳戶、聯絡人和機會篩選器，以尋找（舉例來說）特定產業中帳戶的特定角色聯絡人。 帳戶欄位篩選適用於Salesforce和Microsoft Dynamics 365，相同的欄位可用於[輸出工作流程目標定位](outbound-workflows.md#step-2-configure-targeting-filters)。

帳戶欄位可包含連結的記錄，例如帳戶的&#x200B;**[!UICONTROL 建立者]**。 在&#x200B;**[!UICONTROL 全部]**、**[!UICONTROL 我的連絡人]**&#x200B;和&#x200B;**[!UICONTROL 我的機會連絡人]**&#x200B;檢視中，可以依連絡人的帳戶連結記錄來篩選連絡人。

### 依行銷重點篩選

檢閱由[!DNL Marketo Engage]傳送的潛在客戶並排定其優先順序，包括電子郵件活動、網站造訪及表單填寫。 觸發行銷活動在發生時傳送參與，批次行銷活動在每次執行時傳送合格銷售機會。

若要依行銷重點篩選潛在客戶：

1. Select **[!UICONTROL 篩選器]**。
1. 新增行銷重點篩選並設定活動型別、行銷活動或其他屬性，以聚焦於重要的參與。

每個潛在客戶都會顯示其最新的[!DNL Marketo]活動以及最近的歷史記錄。 活動可顯示潛在客戶到達的方式，例如&#x200B;**[!UICONTROL 從批次行銷活動]**&#x200B;新增。

行銷重點適用於所有生產區域。 若要透過&#x200B;**[!UICONTROL 傳送至Marketo Qualifier]**&#x200B;流程步驟來傳送銷售機會，請參閱[設定行銷重點](marketing-highlights-setup.md)。

## 檢閱潛在客戶詳細資訊

若要開啟潛在客戶設定檔，請選取潛在客戶。 在聯絡潛在客戶之前，請先檢閱相關資訊：

* **AI人員摘要** — 潛在客戶或連絡人及其最近參與的AI寫入快照。 在檢閱個別活動之前，使用摘要快速瞭解人員。 執行[!DNL Marketo Optimizer] Prime或Ultimate的執行個體上有AI人員摘要。
* **活動清單** — 顯示過去90天行銷活動的時間順序清單。
* **時間表檢視** — 顯示過去90天跨管道行銷參與情況的視覺時間表。
* **已檢視內容** — 潛在客戶已檢視的網頁和資產。 若要開啟專案，請選取該專案。

### 產生會議準備

除了長期的AI人員摘要之外，您還可以從&#x200B;**[!UICONTROL 帳戶研究]**&#x200B;旁的&#x200B;**[!UICONTROL 會議研究]**&#x200B;索引標籤，產生針對特定近期通話量身打造的會議準備。

「會議準備」結合有關潛在客戶及其公司的網路研究，以及來自使用您銷售產品的同級客戶之案例研究的證據。 案例研究談話要點可包含可衡量的客戶結果。 這些來源合併為一個簡短的談話要點，依相關性排名。 每個談話要點都會指出它來自案例研究、網路研究還是兩者。 如果沒有相關的案例研究證據，會議準備會使用網頁研究。

* **目標型** — 如果潛在客戶已註冊執行中的輸出工作流程，請選取它。 準備作業會符合該傳出工作流程的目標，例如預約會議或重新與潛在客戶互動。
* **自訂提示** — 輸入您要準備的主題，例如`Focus on renewal risk`或`Prepare for a technical deep dive with their IT leader`。 準備符合您的提示。 只要潛在客戶不在執行中的傳出工作流程中，就可以使用自訂提示選項。

簡介會持續遵循您選擇的傳出工作流程目標或自訂提示。 您產生會議準備的方式不會變更。

>[!MORELIKETHIS]
>
>* [帳戶](accounts.md)
>* [傳出工作流程](outbound-workflows.md)
>* [AI聊天](ai-assistant.md)
