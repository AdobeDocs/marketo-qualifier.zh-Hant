---
title: Adobe Marketo Qualifier中的傳出效能
description: 瞭解如何在Adobe Marketo Qualifier中檢閱組織績效和行銷活動績效報告，以追蹤對外活動和結果。
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/ofBw7JHKkkQaPOeUZ6rreLDAhAfineLveBeVYK-CerQ'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: 9c53860b-cccc-5459-8aaa-1ce63e824212
    internal-label: Reporting
subfeature_v2:
  - id: 273c6647-b67a-5ded-864b-43b39292aeeb
    internal-label: Outbound performance
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: d869dc2cd17714a4ce23c39c625cb70dbbe00036
workflow-type: tm+mt
source-wordcount: '633'
ht-degree: 0%
---

# Adobe Marketo Qualifier中的傳出效能

若要追蹤整個團隊的傳出活動和結果，請在左側導覽中選取&#x200B;**[!UICONTROL 傳出效能]**。 儀表板有兩個檢視： **[!UICONTROL 組織績效]**&#x200B;和&#x200B;**[!UICONTROL 行銷活動績效]**。

![顯示篩選為目前使用者結果之[概觀]索引標籤的輸出效能登陸頁面](assets/outbound-performance-default.png){width="800" zoomable="yes"}

## 篩選和時段

這些控制項會套用至兩個檢視和所有標籤：

* **[!UICONTROL 篩選器]**：若要依團隊成員和行銷活動縮小儀表板的範圍，請選取&#x200B;**[!UICONTROL 篩選器]**。
* **[!UICONTROL 時段]**： Select的報告期間為7、15、30、60、90、180或365天。

**[!UICONTROL 組織績效]** > **[!UICONTROL 總覽]**&#x200B;索引標籤會在您自己的結果上開啟，並設有&#x200B;**[!UICONTROL 依團隊成員篩選]**。 此預設適用於每個使用者，包括管理員。 若要檢視整個組織的結果，請開啟團隊成員篩選器，然後選取&#x200B;**[!UICONTROL 全部清除]**。

## 組織績效

**[!UICONTROL 組織績效]**&#x200B;報告整個團隊的傳出活動和結果。 它有三個標籤： **[!UICONTROL 總覽]**、**[!UICONTROL 電子郵件]**&#x200B;和&#x200B;**[!UICONTROL 任務]**。

### 概觀標籤

**[!UICONTROL 總覽]**&#x200B;索引標籤會摘要輸出結果。 按一下任一方塊以顯示包含該資訊的圖表。

每個圖磚和&#x200B;**[!UICONTROL 效能趨勢]**&#x200B;圖表都遵循團隊成員篩選器和選取的時段。 對於相同的篩選器和期間，**[!UICONTROL 作用中潛在客戶]**&#x200B;和&#x200B;**[!UICONTROL 已預訂的會議]**&#x200B;符合[傳出工作流程]頁面[&#128279;](outbound-workflows.md#review-the-outbound-workflows-overview)上的總覽。 預訂的會議會計算所選期間進行的預訂。

若要檢視已一起預約的有效潛在客戶與會議，請選取&#x200B;**[!UICONTROL 管道]**。

![選取Pipeline的概觀，顯示作用中潛在客戶、已預訂的會議和效能趨勢](assets/outbound-performance-overview-pipeline.png){width="800" zoomable="yes"}

* **圖磚**：管道、電子郵件參與和手動活動，每一項都較上一個時段具有趨勢變更。
* **效能趨勢圖**：所選時段內的傳出效能。
* **[!UICONTROL 團隊活動]**&#x200B;表格：依代表分類的活動。
* **潛在客戶總數**：潛在客戶總數，不限於作用中數量，因此不會少計傳出數量。

### 電子郵件索引標籤

**[!UICONTROL 電子郵件]**&#x200B;索引標籤報告電子郵件數量和有效性：

* **圖磚**：開啟率和點按率，預設為顯示，以便比較不同數量行銷活動的績效。 若要檢視已傳送、已開啟、已點按及已回覆的原始電子郵件計數，請選取切換按鈕。
* **每週電子郵件趨勢圖**：每週的電子郵件活動。
* 每位代表的電子郵件效能表格。 搜尋專案團隊成員的表格以尋找其電子郵件結果，而不需捲動完整清單。

Marketo Qualifier會為「不在辦公室」回覆和退信指派個別的狀態，以便您將其與潛在客戶參與區分開來。

### 任務標籤

**[!UICONTROL 任務]**&#x200B;索引標籤報告手動外聯：

* **圖磚**：電話與LinkedIn訊息完成，包括完成率。
* **任務趨勢圖**：在選取的時段內完成任務。
* 每個代表的工作表。

## 行銷活動績效

**[!UICONTROL 依傳出工作流程行銷活動產生的傳出結果行銷活動績效]**&#x200B;報告：

* **KPI圖磚**：作用中潛在客戶、開啟率、點按率、回覆率，以及已預訂的會議。 系統會依預設顯示開啟和點按率，以便比較不同數量行銷活動的績效。 若要改為檢視原始計數，請選取切換按鈕。
* **行銷活動量度趨勢圖**：所選時段內的行銷活動KPI。
* **[!UICONTROL 行銷活動]**&#x200B;表格：每個行銷活動的電子郵件、會議、通話和LinkedIn訊息活動。 若要以遞增或遞減順序排序所有行銷活動，請選取任何欄標題。 排序涵蓋所有行銷活動，而非僅涵蓋目前檢視的行銷活動。 若要檢視行銷活動的代表層級詳細資訊，請展開其列。 當您排序時，展開的代表列會分組在其行銷活動下。

## 已預訂的會議

**[!UICONTROL 預訂的會議]**&#x200B;計入代表個人預訂頁面上的預訂，包括透過轉寄連結進行的預訂。 每個預訂都會連結至出站工作流程及其背後的代表。 如果潛在客戶透過連結轉寄代表的電子郵件和同事書籍，則會計算該代表的預訂。

請參閱[會議預訂](outbound-workflows.md#meeting-booking)的預訂體驗和已預訂會議的清單。

>[!MORELIKETHIS]
>
>* [傳出工作流程](outbound-workflows.md)
>* [任務](tasks.md)
