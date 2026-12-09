---
title: 管理設定
description: 瞭解如何管理CRM欄位、活動同步、電子郵件選擇退出和其他[!DNL Adobe Marketo Qualifier]管理設定。
feature: Agentic AI, Sales Insights, Account Journeys
role: Admin
internal-label: Administration
autotag-review: '2026-10-08T17:58:28.029Z'
TQID: 'https://experienceleague.adobe.com/2eccZWj1XY7qP20n6GcnBe6PZwNkp0ALhZfOhljwZF8'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: f8f8b877-7295-5853-989f-e21f73bc94c4
    internal-label: Administration
  - id: ace0d1fc-8e69-4e6a-a442-37fc40985eea
    internal-label: Account Qualification Agent
subfeature_v2:
  - id: bdb3c167-3513-52b9-948f-cab8397ca360
    internal-label: Knowledge center
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: d869dc2cd17714a4ce23c39c625cb70dbbe00036
workflow-type: tm+mt
source-wordcount: '1565'
ht-degree: 0%
---

# 管理設定

使用&#x200B;**[!UICONTROL 管理員設定]**&#x200B;來設定CRM整合、管理知識中心，以及設定電子郵件選擇退出。

若要開啟管理頁面，請在左側導覽中選取&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 管理設定]**。

![顯示已連線的Salesforce CRM與欄位對應的管理員設定登陸頁面](assets/admin-settings-default.png){width="800" zoomable="yes"}

[!DNL Adobe Marketo Qualifier]它會連線到Salesforce或Microsoft Dynamics 365。 此連線可讓Account Qualification Agent (AQA)以一致的方式檢視潛在客戶、帳戶、聯絡人、活動和擁有者。 Marketo Qualifier也可以將外聯活動和選擇退出狀態寫回CRM，並將外聯活動與Marketo同步。

若要設定CRM連線、欄位對應和活動同步處理，請移至&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 管理員設定]** > **[!UICONTROL CRM連線]**。 標準使用者可使用已設定的CRM資料和篩選器，但無法變更這些設定。 若要第一次連線CRM，請參閱[開始使用](getting-started.md#connect-your-crm)。

>[!IMPORTANT]
>
>存取&#x200B;**[!UICONTROL 管理員設定]**&#x200B;需要`Marketo Qualifier`和`Marketo Qualifier Admins`使用者群組的成員資格。

## CRM MCP與內嵌外掛程式

Marketo Qualifier會透過下列方式與CRM搭配使用：

* **CRM MCP查詢**—Account Qualification Agent會查詢即時CRM資料，以便回答和深入分析能反映您記錄的目前狀態。
* **內嵌外掛程式**—CRM外掛程式會在您的CRM中顯示[!DNL Marketo Sales Insights] (MSI)深入分析和代理程式資料。 使用外掛程式將潛在客戶新增至[!DNL Marketo Qualifier]。 如需安裝和Salesforce動作設定，請參閱[設定CRM外掛程式](crm-plugin-setup.md)。
* **活動同步** — 管理員開啟&#x200B;**[!UICONTROL 活動同步]**&#x200B;時，外聯活動會同步至CRM和Marketo。

### 排定CRM外掛程式中潛在客戶的優先順序

CRM外掛程式提供預設首頁，代表可以在其中優先處理潛在客戶而不離開CRM。 可用的標籤會依來源和意圖組織工作：

* **[!UICONTROL 首選]** — 已準備好採取動作的潛在客戶建議。
* **[!UICONTROL 我的觀察清單]** — 您正在追蹤的潛在客戶。
* **[!UICONTROL 網站活動]** — 來自已知潛在客戶的最近網站造訪。
* **[!UICONTROL 匿名網路活動]** — 來自未識別訪客的造訪。
* **[!UICONTROL 我的電子郵件]** — 與潛在客戶相關聯的電子郵件參與。
* **[!UICONTROL 網路研討會]** — 網路研討會註冊與出席活動。

每個潛在客戶都可以包含[!DNL Marketo]電子郵件預覽、指向潛在客戶詳細資料的連結，以及LinkedIn研究。 您可以存取的標籤和資料取決於您的CRM外掛程式設定。

## CRM存取範圍

Marketo Qualifier會從CRM讀取使用者、聯絡人、擁有者對應、銷售機會、帳戶、商機和活動。 它會只將記錄的外聯活動和選擇退出狀態寫入到CRM，並將外聯活動同步到Marketo。 您的CRM管理員已在Salesforce或Dynamics中準備API存取。 Marketo Qualifier管理員接著會連線CRM、對應傳入欄位，並選擇是否同步活動。

>[!NOTE]
>
>[開始使用](getting-started.md#connect-your-crm)中的認證步驟說明對CRM物件的讀取存取權。 若要授予CRM設定所需的對應寫入許可權，請和您的CRM管理員合作（如果您開啟活動同步或選擇退出回寫）。

## 對應CRM欄位（傳入對應）

CRM連線之後，請針對連線選取&#x200B;**[!UICONTROL 管理]**，並開啟&#x200B;**[!UICONTROL 輸入對應]**。 傳入對應可控制Marketo Qualifier將哪些CRM欄位提取至應用程式。

1. Select **[!UICONTROL 新增區段]**。
1. 輸入區段名稱和說明。
1. Select實體型別。 系統預設會選取&#x200B;**[!UICONTROL 潛在客戶]**。 **[!UICONTROL 連絡人]**、**[!UICONTROL 帳戶]**&#x200B;和&#x200B;**[!UICONTROL 商機]**&#x200B;也可供使用。
1. 若要匯入CRM欄位，請選取欄位。

   每個欄位列會顯示其&#x200B;**[!UICONTROL 顯示名稱]**、**[!UICONTROL 欄位名稱]**&#x200B;和&#x200B;**[!UICONTROL 資料型別]**。

1. 針對您想要在&#x200B;**[!UICONTROL 潛在客戶]**&#x200B;清單及[對外工作流程目標](outbound-workflows.md#step-2-configure-targeting-filters)中作為篩選器提供的每個潛在客戶、連絡人、帳戶或機會欄位，開啟&#x200B;**[!UICONTROL 可篩選]**。

   支援的型別包括連結至其他CRM記錄的欄位：「擁有者」、「促銷活動」或「父帳戶」，或數值欄位，例如「否」。 員工的。 如果欄位的資料型別支援篩選，或欄位已用於其他區段中，則欄位可篩選。

1. 預覽區段並選取&#x200B;**[!UICONTROL 新增]**。

對應的欄位會顯示在Marketo Qualifier的對應區域中：

* 潛在客戶欄位會顯示在&#x200B;**[!UICONTROL 人員]**&#x200B;索引標籤上。
* 對應的連絡人欄位可在&#x200B;**[!UICONTROL 銷售機會]**&#x200B;清單中顯示為欄。 使用與&#x200B;**[!UICONTROL 連絡人]**&#x200B;清單相同的設定，可篩選的連絡人和帳戶欄位也可用作「銷售機會」篩選。
* 帳戶欄位出現在&#x200B;**[!UICONTROL 帳戶]**&#x200B;索引標籤上。 在具有&#x200B;**[!UICONTROL 帳戶]**&#x200B;實體型別的區段中，將欄位設為可篩選欄位，以便代表可以依其關聯帳戶的屬性（例如產業、地區或帳戶型別）篩選連絡人。
* 機會欄位出現在&#x200B;**[!UICONTROL 帳戶機會]**&#x200B;區段中。 可篩選的商機欄位也會在&#x200B;**[!UICONTROL 我的商機聯絡人]**&#x200B;中顯示為自己的欄，並加上標籤，例如&#x200B;**[!UICONTROL 階段（商機）]**，以便與聯絡人欄位區分開來。

連結至其他CRM記錄的欄位會在潛在客戶清單、潛在客戶頁面及電子郵件個人化權杖中顯示連結記錄的名稱。

帳戶欄位篩選適用於Salesforce和Microsoft Dynamics 365。 代表可以結合可篩選的帳戶、聯絡人和商機欄位，以尋找聯絡人並定義傳出工作流程目標定位條件。

## 設定活動同步（傳出對應）

活動同步會將電子郵件活動和銷售後續活動從傳出工作流程寫入[!DNL Marketo Engage]中的相符人員。 除了追蹤電子郵件參與外，它會在代表完成這些工作時記錄&#x200B;**[!UICONTROL 已預訂的銷售會議]**、**[!UICONTROL 銷售連結連結In活動]**&#x200B;和&#x200B;**[!UICONTROL 銷售電話]**。

活動包括「出站工作流程」名稱、代表、會議或任務詳細資訊。 行銷人員可以在智慧清單、行銷活動、評分和報告中使用它們。 它們會在背景自動記錄，並可在北美、歐洲、中東和非洲及澳洲使用。 如需活動詳細資料和智慧清單範例，請參閱[設定活動同步](integrations.md#configure-activity-sync-outbound-mapping)。

1. 從&#x200B;**[!UICONTROL CRM連線]**，為連線的CRM選取&#x200B;**[!UICONTROL 管理]**。
1. 開啟&#x200B;**[!UICONTROL 輸出對應]**。
1. 開啟&#x200B;**[!UICONTROL 活動同步]**，將Marketo Qualifier外聯活動同步回CRM和Marketo。

當活動同步關閉時，Marketo Qualifier會繼續使用傳入CRM資料，但不會將外聯活動同步至您的CRM或Marketo。

## 設定CRM同步處理規則

當潛在客戶瀏覽輸出工作流程時，Marketo Qualifier可以自動將潛在客戶狀態更新寫回Salesforce和Microsoft Dynamics，以便代表不再手動更新CRM。

### CRM同步規則的作用

更新可針對&#x200B;**[!UICONTROL 銷售機會]**、**[!UICONTROL 連絡人]**、**[!UICONTROL 帳戶]**&#x200B;或&#x200B;**[!UICONTROL 機會]**&#x200B;記錄，而不僅僅是銷售機會。

更新會在這些傳出工作流程時間點觸發：

* 新增至工作流程、已回覆或已預訂的會議
* 由代表移除或工作流程完成，沒有回覆
* 選擇退出或電子郵件已退回

欄位值可使用動態權杖進行個人化，這樣CRM更新就能反映潛在客戶的實際歷程，而非靜態值。 代號可提供代表的姓名、傳出工作流程名稱以及會議日期和時間等詳細資訊。

僅寫入CRM相容的值，一個失敗的欄位不會封鎖其他欄位，且暫時問題會自動重試。 每次更新都會受到追蹤，以便您檢視已同步的專案以及需要注意的專案。

### 設定CRM同步處理規則

若要設定CRM同步處理規則：

1. 在左側導覽列中，展開&#x200B;**[!UICONTROL 管理]**，然後選取&#x200B;**[!UICONTROL 管理設定]** > **[!UICONTROL CRM連線]**。
1. Select針對連線的CRM **[!UICONTROL 管理]**，然後選取&#x200B;**[!UICONTROL 同步處理規則]**。
1. 選擇目標CRM實體和欄位，將其對應至上方的工作流程時刻，然後開啟切換按鈕。

設定CRM同步規則後，銷售團隊即可檢視潛在客戶、聯絡人、帳戶和商機的準確、最新狀態，減少資料延遲和手動工作。

## 建立知識中心行動手冊 {#knowledge-center}

**[!UICONTROL 知識中心]**&#x200B;可讓Account Qualification Agent (AQA)存取您的銷售資料。 Marketo Qualifier使用這些資料來產生研究、資格深入分析和外展活動，以反映貴組織的銷售方式。 只有管理員可以建置和管理行動手冊。

![知識中心](assets/knowledge-center.png){width="800" zoomable="yes"}

1. 在左側導覽列中，展開&#x200B;**[!UICONTROL 管理]**，選取&#x200B;**[!UICONTROL 管理設定]**，然後選取&#x200B;**[!UICONTROL 知識中心]**。
1. 設定Marketo Qualifier用來研究您的公司及草擬電子郵件的&#x200B;**[!UICONTROL 公司名稱]**&#x200B;和&#x200B;**[!UICONTROL 公司URL]**。
1. 以PDF、PPTX或DOCX格式上傳銷售重頭戲、理想客戶設定檔(ICP)、定位指南和其他銷售宣傳品。
1. Select **[!UICONTROL 建置行動手冊]**。

此頁面會顯示最近建立的Playbook狀態，並會在您上傳內容後提供下一個動作。 若要在建置後擷取最新狀態，請選取&#x200B;**[!UICONTROL 重新整理]**。

每個上傳的檔案也會顯示其處理狀態（例如&#x200B;**[!UICONTROL 就緒]**）以及上次更新的時間。

>[!NOTE]
>
>行動手冊最多可能需要24小時的時間處理。

當教戰手冊準備就緒時，代表可以在兩個地方使用它：

* **傳出電子郵件提示** — 在接觸點提示中，命名檔案並描述要使用的內容。 例如，輸入`Use the ABC positioning guide from the Knowledge Center and focus on the security value proposition`。 請參閱[設定接觸點](outbound-workflows.md#step-3-generate-and-review-touchpoints)。
* **AI聊天**：請參考您問題中的知識中心。 例如，輸入`From the Knowledge Center, help me position the security solution for ABC Corp before tomorrow's call`。 檢視[AI聊天](ai-assistant.md)。

在這兩種情況下，產生的內容都會反映行動手冊中的訊息，而非一般研究。

## 設定全域電子郵件選擇退出

1. 在左側導覽列中，展開&#x200B;**[!UICONTROL 管理]**&#x200B;並選取&#x200B;**[!UICONTROL 管理設定]**。
1. 在&#x200B;**[!UICONTROL 合規性]**&#x200B;下的Select **[!UICONTROL 電子郵件設定]**。
1. 若要將取消訂閱頁尾附加至傳出電子郵件，請開啟每封電子郵件中的&#x200B;**[!UICONTROL 包含選擇退出連結]**。
1. 在&#x200B;**[!UICONTROL 選擇退出訊息範本]**&#x200B;中輸入頁尾文字。 納入顯示取消訂閱連結的`{opt_out_link}`權杖。

設定會自動儲存。

當潛在客戶選取連結時，Marketo Qualifier會停止向該潛在客戶傳送電子郵件，並將選擇退出狀態同步到連線的CRM。 Marketo Qualifier會辨識潛在客戶電子郵件回覆中的選擇退出請求（例如「請停止傳送電子郵件給我」或「取消訂閱」），並將潛在客戶標示為選擇退出。 套用相同的&#x200B;**[!UICONTROL 選擇退出]**&#x200B;狀態和徽章，且不會傳送進一步的接觸點。 不需要其他設定。 未明確要求停止的回覆（例如「目前未要求」）不會視為選擇退出。 檢視回覆中的[選擇退出請求](outbound-workflows.md#opt-out-requests-in-replies)。

## 參考資料：範例API引數

您的CRM團隊可以使用這些範例，確認會傳回預期的潛在客戶欄位的讀取存取權。

### Dynamics OData範例

```text
$select=fullname,_ownerid_value,leadid,emailaddress1,jobtitle,statuscode,createdon,modifiedon,statecode
$filter=_ownerid_value eq '<crmUserId>' [AND additional filters]
$expand=Lead_ActivityPointers(...),parentaccountid(...)
$orderby=modifiedon desc
```

### Salesforce SOQL範例

```sql
SELECT Id, Salutation, FirstName, LastName, Name, Title, Company, Email,
  LeadSource, Status, OwnerId, LastModifiedDate, LastActivityDate, CreatedDate,
  (SELECT Id, Subject, ActivityDate, Status FROM Tasks ORDER BY ActivityDate DESC LIMIT 1),
  (SELECT Id, Subject, ActivityDateTime FROM Events ORDER BY ActivityDateTime DESC LIMIT 1)
FROM Lead
WHERE OwnerId = '<crmUserId>' AND IsDeleted = false
ORDER BY LastModifiedDate DESC
```

>[!MORELIKETHIS]
>
>* [開始使用](getting-started.md)
>* [潛在客戶](prospects.md)
