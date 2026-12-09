---
audience: end-user
title: 在Experience Platform UI中建立和管理與Federated資料庫的連線
description: 瞭解如何在Experience Platform UI中建立和管理與Federated資料庫的連線。
TQID: https://experienceleague.adobe.com/6-pzawt2ndn2MKLyYLXPMy-ec1SIOsQI5frTt9IqOX0
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: fc7979f3-56c3-43ca-9784-f1ea3dc69c4b
    internal-label: Integrations
topic_v2:
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 10dcdd07bea2a69db4f2413faa7979d3c58de318
workflow-type: tm+mt
source-wordcount: '4460'
ht-degree: 7%
---
# 在Experience Platform UI中建立連線

>[!AVAILABILITY]
>
>新的統一連線體驗僅適用於特定客戶。 如需詳細資訊，請聯絡Adobe客戶服務。
>
>如果您沒有新連線體驗的存取權，請閱讀[連線概觀](./home.md)。
>
>若要存取連線，您需要下列其中一個許可權：
>
>-**管理同盟資料庫**
>-**檢視同盟資料庫**
>
>如需有關必要權限的詳細資訊，請參閱[存取控制指南](/help/governance-privacy-security/access-control.md)。

Experience Platform同盟對象構成可讓您從協力廠商資料倉儲建立及擴充對象，並將對象匯入至Adobe Experience Platform。

## 支援的資料庫 {#supported-databases}

>[!CONTEXTUALHELP]
>id="platform_sources_snowflake_privatekey"
>title="私密金鑰"
>abstract="暫時的空白內容。"

>[!CONTEXTUALHELP]
>id="platform_sources_snowflake_keyfilepath"
>title="金鑰檔案路徑"
>abstract="暫時的空白內容。"

若要使用同盟資料庫和Adobe Experience Platform，您必須先建立兩個來源之間的連線。 透過同盟對象構成，您可以連線至下列資料庫。

- Amazon Redshift
- Azure Synapse Analytics
- 資料磚
- Google BigQuery
- Microsoft Fabric
- Oracle
- Snowflake
- Teradata
- Vertica Analytics

## 建立連線 {#create}

>[!CONTEXTUALHELP]
>id="platform_sources_serverip"
>title="伺服器 IP"
>abstract="需要將這些 IP 位址加入允許清單才能連線到資料庫。"

若要建立連線，請在&#x200B;**[!UICONTROL 連線]**&#x200B;區段中選取&#x200B;**[!UICONTROL 來源]**。

「來源」目錄隨即顯示。 Select **[!UICONTROL 同盟資料]**，以檢視貴組織可用的同盟資料庫清單。

![來源目錄中的Federated Data區段已反白顯示。](/help/connections/assets/integrated/federated-data-sources.png)

選取同盟資料庫型別後，如果您要建立新連線，請選取&#x200B;**[!UICONTROL 設定]**，如果您使用現有連線，請選取&#x200B;**[!UICONTROL 新增資料]**。

連線帳戶頁面隨即顯示。 您可以使用&#x200B;**現有**&#x200B;帳戶或建立&#x200B;**新**&#x200B;帳戶。

### 現有帳戶 {#existing-account}

如果您選取&#x200B;**[!UICONTROL 現有帳戶]**，您可以選擇先前建立的其中一個來源連線。

![顯示現有帳戶區段的範例。](/help/connections/assets/integrated/existing-account.png)

>[!NOTE]
>
>若要使用私人連結或VPN來要求安全連線，您&#x200B;**必須**&#x200B;已授權Privacy and Security Shield或Healthcare Shield。

### 新帳戶 {#new-account}

如果您選取&#x200B;**[!UICONTROL 新帳戶]**，則會顯示連線詳細資訊頁面。 您可以在此頁面設定連線的詳細資訊，包括帳戶名稱、說明和帳戶驗證詳細資訊。 帳戶驗證區段會根據先前選擇的資料庫型別而有所不同。

>[!BEGINTABS]

>[!TAB Amazon Redshift]

>[!AVAILABILITY]
>
>僅支援Amazon Redshift AWS、Amazon Redshift Spectrum和Amazon Redshift Serverless。
>
>此外，也支援透過私人連結安全存取您的外部Amazon Redshift資料倉儲。

選取Amazon Redshift後，您可以新增下列詳細資料：

| 欄位 | 說明 |
| ----- | ----------- |
| 伺服器 | 資料來源的名稱。 |
| 帳戶 | 帳戶的使用者名稱。 |
| 密碼 | 帳戶的密碼。 |
| 資料庫 | 資料庫的名稱。 若在伺服器名稱中指定此專案，此欄位可保留空白。 |
| 工作結構描述 | 用於工作表的資料庫綱要名稱。 如需有關此功能的詳細資訊，請參閱[Amazon結構描述檔案](https://docs.aws.amazon.com/redshift/latest/dg/r_Schemas_and_tables.html){target="_blank"}。<br/><br/>**注意：**&#x200B;只要您擁有連線至此結構描述的必要許可權，就可以使用資料庫的任何結構描述，包括用於暫時資料處理的結構描述。 但是，當使用相同資料庫連線多個沙箱時，**必須**&#x200B;使用不同的工作結構描述。 |

>[!TAB Azure Synapse Analytics]

>[!NOTE]
>
>如果您想要使用Azure Synapse Analytics建立安全連線，請聯絡您的Adobe客戶服務代表。

選取Azure Synapse Analytics後，您可以新增下列詳細資料：

| 欄位 | 說明 |
| ----- | ----------- |
| 伺服器 | Azure Synapse伺服器的URL。 |
| 帳戶 | Azure應用程式註冊的應用程式識別碼（**使用者端識別碼**）。 |
| 密碼 | Azure應用程式的&#x200B;**使用者端密碼**&#x200B;值。 |
| 資料庫 | 資料庫的名稱。 若在伺服器名稱中指定此專案，此欄位可保留空白。 |
| 選項 | 連線的其他選項。 對於Azure Synapse Analytics，您可以指定聯結器支援的驗證型別。 目前，同盟對象構成支援`ActiveDirectoryMSI`。 如需連線字串的詳細資訊，請參閱Microsoft檔案[&#128279;](https://learn.microsoft.com/en-us/sql/connect/odbc/using-azure-active-directory?view=sql-server-ver15#example-connection-strings){target="_blank"}中的連線字串範例區段。 |

或者，您也可以使用服務主體驗證，安全地設定您的Azure Synapse Analytics連線。 您應該使用服務主體驗證來進行生產等級的整合以及自動化案例。

+++ 先決條件

在設定您的服務主要驗證之前，請注意下列必要條件：

- 可存取Microsoft Entra ID的Azure訂閱
- Azure Synapse工作區和資料庫
- 建立應用程式註冊的許可權
- 管理Azure Synapse資料庫角色的許可權
- 更新同盟資料庫設定的許可權

+++

在Azure入口網站中，您必須先建立新的應用程式註冊。 為應用程式指定唯一名稱后，Select **註冊**。 **總覽**&#x200B;頁面隨即顯示。 請務必記下&#x200B;**應用程式（使用者端） ID**&#x200B;和&#x200B;**目錄（租使用者） ID**&#x200B;值。

![總覽頁面中的應用程式（使用者端） ID已反白顯示。](/help/connections/assets/home/azure-client-id.png)

在新註冊的應用程式中，選取&#x200B;**憑證與密碼**。 從這裡，選取&#x200B;**使用者端密碼**&#x200B;區段中的&#x200B;**新增使用者端密碼**&#x200B;以建立新的使用者端密碼。 提供說明和到期之後，選取&#x200B;**新增**&#x200B;以產生使用者端密碼。

>[!IMPORTANT]
>
>產生使用者端密碼之後，請複製並安全地儲存您的&#x200B;**使用者端密碼值**。 此值將&#x200B;**不會**&#x200B;再次顯示。

現在您已產生使用者端密碼，您必須確定您已授與資源的&#x200B;**服務主體**&#x200B;身分識別。

如需將身分指派給資源的詳細資訊，請參閱[Azure Synapse Analytics的Managed身分指南](https://learn.microsoft.com/en-us/azure/synapse-analytics/synapse-service-identity)。

由於您已完成所有Azure端設定，您現在可以設定同盟對象構成端設定。

在您的Azure Synapse連線中，設定下列設定詳細資料：

| 欄位 | 說明 |
| ----- | ----------- |
| 伺服器 | Azure Synapse伺服器的URL。 |
| 帳戶 | Azure應用程式註冊的應用程式識別碼（**使用者端識別碼**）。 |
| 密碼 | Azure應用程式的&#x200B;**使用者端密碼**&#x200B;值。 |
| 資料庫 | 資料庫的名稱。 若在伺服器名稱中指定此專案，此欄位可保留空白。 |
| 選項 | 連線的其他選項。 若要使用服務主體驗證，您必須設定`Authentication="ActiveDirectoryServicePrincipal"`。 |

>[!TAB 資料磚]

>[!NOTE]
>
>支援透過私人連結安全存取您的外部DataBricks資料倉儲。 這包括通過私人連結與Amazon Web Services (AWS)上託管的DataBricks資料庫的安全連線，以及透過VPN與Microsoft Azure上託管的DataBricks資料庫的安全連線。 請聯絡您的 Adobe 代表，以取得設定安全存取的協助。

選取DataBricks後，您可以選擇連線至同盟對象構成時要使用的驗證方法。

如果您選取&#x200B;**[!UICONTROL 基本驗證]**，您可以新增下列登入詳細資料：

| 欄位 | 說明 |
| ----- | ----------- |
| 伺服器 | DataBricks伺服器的名稱。 |
| 密碼 | DataBricks伺服器的存取權杖。 如需有關這個值的詳細資訊，請閱讀有關個人存取權杖[&#128279;](https://docs.databricks.com/aws/en/dev-tools/auth/pat){target="_blank"}的DataBricks檔案。 |

如果您選取&#x200B;**[!UICONTROL OAuth2驗證代碼]**，您可以新增下列詳細資料：

| 欄位 | 說明 |
| ----- | ----------- |
| 伺服器 | DataBricks伺服器的名稱。 |
| 用戶端 ID | DataBricks伺服器的使用者端ID。 此欄位在OAuth 2.0驗證期間用於識別應用程式，並像是您專案的使用者名稱。 |
| 使用者端密碼 | DataBricks伺服器的使用者端密碼。 此機密認證會與使用者端ID一起核發，並作為您專案的密碼。 |
| 存取範圍 | 預先填入的資訊會列出您的OAuth權杖在您的DataBricks伺服器中獲授權的範圍。 |

如果您選取&#x200B;**[!UICONTROL 服務主體驗證]**，您可以新增下列詳細資料：

| 欄位 | 說明 |
| ----- | ----------- |
| 伺服器 | DataBricks伺服器的名稱。 |
| 用戶端 ID | DataBricks伺服器的使用者端ID。 此欄位的作用就像專案的使用者名稱。 |
| 使用者端密碼 | DataBricks伺服器的使用者端密碼。 此欄位的作用就像專案的密碼。 |

輸入登入詳細資訊後，您可以新增下列資訊：

| 欄位 | 說明 |
| ----- | ----------- |
| HTTP 路徑 | 叢集或倉儲的路徑。 如需有關路徑的詳細資訊，請閱讀有關連線詳細資料[&#128279;](https://docs.databricks.com/aws/en/integrations/compute-details){target="_blank"}的DataBricks檔案。 |
| 目錄 | DataBricks目錄的名稱。 如需有關DataBricks中目錄的詳細資訊，請閱讀有關目錄[&#128279;](https://docs.databricks.com/aws/en/catalogs/){target="_blank"}的DataBricks檔案 |
| 工作結構描述 | 用於工作表的資料庫綱要名稱。 <br/><br/>**注意：**&#x200B;只要您擁有連線至此結構描述所需的許可權，就可以使用資料庫中的&#x200B;**any**&#x200B;結構描述，包括用於暫時資料處理的結構描述。 但是，當使用相同資料庫連線多個沙箱時，**必須**&#x200B;使用不同的工作結構描述。 |
| 選項 | 連線的其他選項。 下表列出可用的選項。 |

對於DataBricks，您可以設定下列其他選項：

| 選項 | 說明 |
| ------- | ----------- |
| TimeZoneName | 要使用的時區名稱。 此值代表`TIMEZONE`工作階段引數。 如需時區的詳細資訊，請閱讀[時區](https://docs.databricks.com/aws/en/sql/language-manual/parameters/timezone#:~:text=The%20system%20default%20is%20UTC%20.){target="_blank"}的DataBricks檔案。 |

>[!TAB Google BigQuery]

>[!NOTE]
>
>支援透過VPN安全存取您的外部Google BigQuery資料倉儲。

選取Google BigQuery後，您可以選擇在與同盟對象構成連線時要使用的驗證方法。

如果您選取&#x200B;**[!UICONTROL 基本驗證]**，可以新增下列登入資訊：

| 欄位 | 說明 |
| ----- | ----------- |
| 服務帳戶 | 您的服務帳戶的電子郵件地址。 如需詳細資訊，請參閱[Google雲端服務帳戶檔案](https://cloud.google.com/iam/docs/service-accounts-create){target="_blank"}。 |
| 金鑰檔案路徑 | 貼上從Google Cloud下載的Google Cloud服務帳戶金鑰檔案的完整JSON內容。 包含整個JSON物件，從左大括弧(`{`)到右大括弧(`}`)。<br><br>**重要：** **金鑰檔案路徑**&#x200B;欄位必須是服務帳戶金鑰檔案的完整JSON內容，而不是檔案路徑。 請勿輸入檔案路徑、部分JSON內容或金鑰檔案的修改版本。 |

如果您選取&#x200B;**[!UICONTROL OAuth2授權代碼]**，您可以新增下列登入資訊：

>[!NOTE]
>
>使用OAuth 2.0連線至Google BigQuery之前，您需要在Google Cloud專案中設定重新導向URL。 將重新導向URL `https://fac-oauth.adobe.io/oauth`新增至OAuth 2.0使用者端ID設定下的Google Cloud專案。

| 欄位 | 說明 |
| ----- | ----------- |
| 用戶端 ID | 來自您Google BigQuery專案的使用者端ID。 此欄位的作用就像專案的使用者名稱。 |
| 使用者端密碼 | 來自您Google BigQuery專案的使用者端密碼。 此欄位的作用就像專案的密碼。 |
| 存取範圍 | 預先填入的資訊會列出您的Google雲端資源中OAuth權杖獲授權的範圍。 |

Select **[!UICONTROL 登入]**&#x200B;以完成您的驗證。

若您選取&#x200B;**[!UICONTROL WIF]**，您就不&#x200B;**需要**&#x200B;提供任何登入資訊。 不過，您&#x200B;**必須**&#x200B;將使用者端程式庫組態新增為&#x200B;**[!UICONTROL 組態檔路徑]**。 如需使用者端程式庫組態的詳細資訊，請閱讀[Google BigQuery （工作負荷識別同盟）組態區段](#wif-configuration)。

輸入您的登入詳細資訊後，您可以新增以下詳細資訊：

| 欄位 | 說明 |
| ----- | ----------- |
| 專案 | 專案的ID。 如需詳細資訊，請閱讀[Google Cloud專案檔案](https://cloud.google.com/resource-manager/docs/creating-managing-projects){target="_blank"}。 |
| 資料集 | 資料集的名稱。 如需詳細資訊，請參閱[Google Cloud資料集檔案](https://cloud.google.com/bigquery/docs/datasets-intro){target="_blank"}。 |
| 設定檔案路徑 | 到伺服器的組態檔。 僅支援`json`個檔案。 |
| Google貯體位置 | Google貯體的位置。 只有在構成中使用&#x200B;**變更維度**&#x200B;活動時，才需要新增此欄位。 如需詳細資訊，請參閱[Google雲端儲存貯體位置檔案](https://docs.cloud.google.com/storage/docs/locations){target="_blank"}。 |
| 使用REST API聯結器 | 可讓您使用REST API聯結器的切換。 如果您使用基本驗證，則此選項僅&#x200B;**可用**。 |
| 選項 | 連線的其他選項。 下表列出可用的選項。 |

若為Google BigQuery，您可以設定下列其他選項：

| 選項 | 說明 |
| ------- | ----------- |
| ProxyType | 用來連線至BigQuery的Proxy型別。 支援的值包括`HTTP`、`http_no_tunnel`、`socks4`和`socks5`。 |
| ProxyHost | 可以連線到Proxy的主機名稱或IP位址。 |
| ProxyUid | 執行Proxy的連線埠號碼。 |
| ProxyPwd | Proxy密碼。 |
| bgpath | **注意：**&#x200B;這僅適用於&#x200B;**大量載入工具** (Cloud SDK)。<br/><br/> 伺服器上雲端SDK bin目錄的路徑。 如果您已將`google-cloud-sdk`目錄移至其他位置，或想避免使用PATH變數，您才需要設定此專案。 |
| GCloudConfigName | **注意：**&#x200B;這僅適用於7.3.4版以上的&#x200B;**大量載入工具** (Cloud SDK)。<br/><br/> 儲存載入資料之引數的設定名稱。 預設值為`accfda`。 |
| GCloudDefaultConfigName | **注意：**&#x200B;這僅適用於7.3.4版以上的&#x200B;**大量載入工具** (Cloud SDK)。<br/><br/> 為重新建立用於載入資料的主要組態而使用的暫存組態名稱。 預設值為`default`。 |
| GCloudRecreateConfig | **注意：**&#x200B;這僅適用於7.3.4版以上的&#x200B;**大量載入工具** (Cloud SDK)。<br/><br/> 布林值，可讓您決定大量載入機制是否應該自動重新建立、刪除或修改Google Cloud SDK設定。 如果此值設定為`false`，大量載入機制會使用電腦上的現有組態來載入資料。 如果此值設定為`true`，請確定您的設定已正確設定 — 否則，將會顯示`No active configuration found. Please either create it manually or remove the GCloudRecreateConfig option`錯誤，而且載入機制將還原為預設載入機制。 |
| **restEndpoint** | 您Apigee Proxy的端點。 只有在搭配Apigee Proxy使用REST-API聯結器時，才需要使用此選項。 如果您使用Apigee Proxy，請啟用&#x200B;**使用REST API聯結器**&#x200B;設定。 如需設定的詳細資訊，請參閱[Google BigQuery Apigee閘道支援區段](#apigee)。 |

>[!TAB Microsoft光纖]

選取「Microsoft光纖」後，您可以新增下列詳細資訊：

| 欄位 | 說明 |
| ----- | ----------- |
| 伺服器 | Microsoft光纖伺服器的URL。 |
| 應用程式ID | Microsoft光纖的應用程式ID。 如需應用程式ID的詳細資訊，請參閱應用程式設定[&#128279;](https://learn.microsoft.com/en-us/fabric/workload-development-kit/create-entra-id-app){target="_blank"}的Microsoft Fabric檔案。 |
| 用戶端密碼 | 應用程式的使用者端密碼。 如需有關使用者端密碼的詳細資訊，請參閱應用程式設定[&#128279;](https://learn.microsoft.com/en-us/fabric/workload-development-kit/create-entra-id-app#step-8-generate-a-secret-for-your-application){target="_blank"}的Microsoft光纖檔案。 |
| 選項 | 連線的其他選項。 下表列出可用的選項。 |

對於Microsoft Fabric，您可以設定下列其他選項：

| 選項 | 說明 |
| ------ | ----------- |
| Authentication | 聯結器使用的驗證型別。 支援的值包括： `ActiveDirectoryMSI`。 如需詳細資訊，請閱讀有關倉儲連線的[Microsoft檔案](https://learn.microsoft.com/en-us/fabric/data-warehouse/connectivity){target="_blank"}。 |

>[!TAB Oracle]

>[!NOTE]
>
>同盟對象構成支援同盟連線設定，可在11g版或更新版本上使用Oracle資料庫，並託管於AWS、Azure、Exadata或私人雲端（只要可透過外部網路存取）。 如果您有任何與Oracle資料庫設定相關的進一步查詢，或需要建立與Oracle的安全連線，請聯絡您的Adobe客戶服務代表。

選取Oracle後，您可以新增下列詳細資料：

| 欄位 | 說明 |
| ----- | ----------- |
| 伺服器 | Oracle伺服器的URL。 |
| 帳戶 | 帳戶的使用者名稱。 |
| 密碼 | 帳戶的密碼。 |

>[!TAB Snowflake]

>[!NOTE]
>
>支援透過私人連結，安全地存取外部 Snowflake 資料倉儲。 請注意，您的 Snowflake 帳戶必須託管在 Amazon Web Services (AWS) 或 Azure 上，並且與您的聯合客群構成環境位於同一區域。 請聯絡您的 Adobe 代表，協助您設定 Snowflake 帳戶的安全存取權。

選取Snowflake後，您可以選擇連線至同盟對象構成時要使用的驗證方法。

如果您選取&#x200B;**[!UICONTROL 基本驗證]**，可以新增下列登入資訊：

| 欄位 | 說明 |
| ----- | ----------- |
| 伺服器 | 伺服器的名稱。 |
| 使用者 | 帳戶的使用者名稱。 |
| 密碼 | 帳戶的密碼。 |

如果您選取&#x200B;**[!UICONTROL 金鑰組驗證]**，可以新增下列登入資訊：

| 欄位 | 說明 |
| ----- | ----------- |
| 伺服器 | 伺服器的名稱。 |
| 使用者 | 帳戶的使用者名稱。 |
| 私密金鑰 | 帳戶的私密金鑰。 僅支援`.pem`個檔案。 |
| 密碼 | （選用）帳戶的密碼。 |

如果您選取&#x200B;**[!UICONTROL OAuth2授權代碼]**，您可以新增下列登入資訊：

>[!NOTE]
>
>使用OAuth 2.0連線至Snowflake之前，您需要在Snowflake OAuth整合物件中設定重新導向URL。 將重新導向URL `https://fac-oauth.adobe.io/oauth`新增至您的Snowflake OAuth整合設定。

| 欄位 | 說明 |
| ----- | ----------- |
| 伺服器 | 伺服器的名稱。 |
| 用戶端 ID | 來自您Snowflake專案的使用者端ID。 此欄位的作用就像專案的使用者名稱。 |
| 使用者端密碼 | 您Snowflake專案的使用者端密碼。 此欄位的作用就像專案的密碼。 |

Select **[!UICONTROL 登入]**&#x200B;以完成您的驗證。

輸入您的登入詳細資訊後，您可以新增以下詳細資訊：

| 欄位 | 說明 |
| ----- | ----------- |
| 資料庫 | 資料庫的名稱。 若在伺服器名稱中指定此專案，此欄位可保留空白。 |
| 工作結構描述 | 用於工作表的資料庫綱要名稱。 <br/><br/>**注意：**&#x200B;只要您擁有連線至此結構描述所需的許可權，就可以使用資料庫中的&#x200B;**any**&#x200B;結構描述，包括用於暫時資料處理的結構描述。 但是，當使用相同資料庫連線多個沙箱時，**必須**&#x200B;使用不同的工作結構描述。 |
| 私密金鑰 | Snowflake帳戶的Base64編碼私密金鑰。 您可以產生加密或未加密的私密金鑰。 如果您使用加密的私密金鑰，則在對Experience Platform進行驗證時，也必須提供私密金鑰複雜密碼。 如需詳細資訊，請參閱[擷取Snowflake私密金鑰](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/sources/connectors/databases/snowflake)的指南。 |
| 私密金鑰密碼短語 | 私密金鑰複雜密碼是附加的安全性層級，在使用加密的私密金鑰進行驗證時必須使用此層級。 如果您使用未加密的私密金鑰，則不需要提供複雜密碼。 |
| 選項 | 連線的其他選項。 下表列出可用的選項。 |

若為Snowflake，您可以設定下列其他選項：

| 選項 | 說明 |
| ------- | ----------- |
| workschema | 用於工作表的資料庫綱要名稱。 |
| TimeZoneName | 要使用的時區名稱。 此值代表`TIMEZONE`工作階段引數。 依預設，系統會使用系統時區。 如需時區的詳細資訊，請參閱時區[&#128279;](https://docs.snowflake.com/en/sql-reference/parameters#timezone){target="_blank"}的Snowflake檔案。 |
| WeekStart | 您希望一週開始的日期。 此值代表`WEEK_START`工作階段引數。 如需周開始的詳細資訊，請參閱周開始引數[&#128279;](https://docs.snowflake.com/en/sql-reference/parameters#week-start){target="_blank"}的Snowflake檔案 |
| UseCachedResult | 布林值，判斷是否將使用Snowflake的快取結果。 此值代表`USE_CACHED_RESULTS`工作階段引數。 預設情況下，此值會設為true。 如需此引數的詳細資訊，請參閱有關持續結果[&#128279;](https://docs.snowflake.com/en/user-guide/querying-persisted-results){target="_blank"}的Snowflake檔案。 |
| bulkThreads | 用於Snowflake大量載入器的執行緒數量。 新增的執行緒越多，大量載入的效能就越好。 預設情況下，此值設為1。 |
| chunkSize | 每個大量載入器區塊的檔案大小。 與更多執行緒同時使用時，您可以改善大量載入的效能。 預設情況下，此值會設為128 MB。 如需區塊大小的詳細資訊，請閱讀有關準備資料檔案的[Snowflake檔案](https://docs.snowflake.com/en/user-guide/data-load-considerations-prepare){target="_blank"}。 |
| StageName | 預先布建的內部預備環境名稱。 這可用於大量載入，而非建立新的臨時階段。 |

>[!TAB Teradata]

>[!NOTE]
>
>若要與Teradata連線，您&#x200B;**必須**&#x200B;完成各種必要條件，包括安裝資料庫驅動程式。 如需詳細資訊，請聯絡您的Adobe客戶服務代表。

選取Teradata後，您可以新增下列詳細資料：

| 欄位 | 說明 |
| ----- | ----------- |
| 伺服器 | Teradata伺服器的URL。 |
| 帳戶 | 資料庫用於「開放式資料庫連線(ODBC)」階段作業的使用者名稱。 |
| 密碼 | 用來連線至ODBC工作階段的密碼。 |
| 資料庫 | 資料庫的名稱。 |
| 選項 | 連線的其他選項。 若為Teradata，列出的兩個選項都是&#x200B;**必須新增的**。 下表列出可用的選項。 |

若為Teradata，您可以設定下列其他選項：

| 選項 | 說明 |
| ------- | ----------- |
| `workTableSchema` | 工作表的結構描述名稱。 |
| `ODBCLib` | 系統ODBC程式庫的位置，如果您將Teradata與其他ODBC混合，則可以使用此位置。 |

>[!TAB Vertica Analytics]

選取Vertica Analytics後，您可以新增下列詳細資料：

| 欄位 | 說明 |
| ----- | ----------- |
| 伺服器 | Vertica Analytics伺服器的URL。 |
| 帳戶 | 帳戶的使用者名稱。 |
| 密碼 | 帳戶的密碼。 |
| 資料庫 | 資料庫的名稱。 若在伺服器名稱中指定此專案，此欄位可保留空白。 |
| 工作結構描述 | 用於工作表的資料庫綱要名稱。 <br/><br/>**注意：**&#x200B;只要您擁有連線至此結構描述所需的許可權，就可以使用資料庫中的&#x200B;**any**&#x200B;結構描述，包括用於暫時資料處理的結構描述。 但是，當使用相同資料庫連線多個沙箱時，**必須**&#x200B;使用不同的工作結構描述。 |
| 選項 | 連線的其他選項。 下表列出可用的選項。 |

若為Vertica Analytics，您可以設定下列其他選項：

| 選項 | 說明 |
| ------- | ----------- |
| TimeZoneName | 要使用的時區名稱。 此值代表`TIMEZONE`工作階段引數。 如需時區的詳細資訊，請參閱[時區](https://docs.vertica.com/24.1.x/en/admin/configuring-db/config-procedure/using-time-zones-with/){target="_blank"}的Vertica Analytics檔案 |

>[!ENDTABS]

新增連線的詳細資料後，請注意下列額外設定：

>[!NOTE]
>
>若要針對指定的資料庫使用同盟對象構成，您必須允許與該資料庫相關聯的IP位址清單&#x200B;**所有**。

| 設定 | 詳細資料 |
| -------- | ------- |
| 啟用連線 | 布林值切換，決定是否自動啟用連線。 |
| 伺服器 IP | 顯示需要列入允許清單才能連線到資料庫之IP位址的彈出視窗。 |
| 測試連線 | 可讓您驗證您的設定詳細資料。 |

您現在可以選取&#x200B;**[!UICONTROL 連線至來源]**&#x200B;來設定資料庫連線的結構描述詳細資料。

## 結構描述選擇 {#schema-selection}

**[!UICONTROL 結構描述選擇]**&#x200B;頁面就會顯示。 您可以在此頁面定義同盟資料庫連線的綱要。

![[新增資料表]按鈕在[新增資料]畫面中反白顯示。](/help/data-modelling/assets/integrated/select-add-table.png)

如需設定結構描述詳細資料的詳細資訊，請參閱[結構描述指南](/help/data-modelling/schemas-integrated.md)。

選擇您的結構描述後，選取&#x200B;**[!UICONTROL 下一步]**&#x200B;以繼續。

## 檢閱 {#review}

**[!UICONTROL 檢閱]**&#x200B;頁面隨即顯示。 您可以在此頁面複查同盟資料庫連線的詳細資訊。 如果詳細資料看起來正確，請選取&#x200B;**[!UICONTROL 完成]**&#x200B;以建立連線。

![顯示[檢閱]頁面。 此頁面顯示連線詳細資料和結構描述資訊。](/help/connections/assets/integrated/review.png)

已建立連線。 出現快顯視窗，要求您&#x200B;**[!UICONTROL 檢視結構描述]**&#x200B;或&#x200B;**[!UICONTROL 建立關係]**。 如果您選取&#x200B;**[!UICONTROL 檢視結構描述]**，則會顯示[結構描述瀏覽](/help/data-modelling/schemas-integrated.md#edit-a-schema)頁面。 如果您選取&#x200B;**[!UICONTROL 建立關係]**，則會顯示[實體圖表](/help/data-modelling/schemas-integrated.md#edit-relationships)頁面。

## 編輯連線 {#edit-connection}

如果您需要編輯來源連線的登入詳細資料，請選取&#x200B;**[!UICONTROL 來源]**，然後選取&#x200B;**[!UICONTROL 帳戶]**。

![[帳戶]按鈕已反白顯示，顯示來源帳戶瀏覽頁面。](/help/connections/assets/integrated/select-accounts.png)

來源聯結器瀏覽頁面隨即顯示。 尋找要更新的來源聯結器，選取![三個點](/help/assets/icons/more.png)，然後選取&#x200B;**[!UICONTROL 編輯詳細資料]**。

![[編輯詳細資料]按鈕已反白顯示。](/help/connections/assets/integrated/select-edit-details.png)

**[!UICONTROL 編輯帳戶詳細資料]**&#x200B;彈出視窗即會顯示。 在此彈出視窗上，您可以更新同盟資料庫來源連線的詳細資料。

![顯示[編輯帳戶詳細資料]彈出視窗。](/help/connections/assets/integrated/edit-account-details.png)

## 附錄 {#appendix}

下列附錄說明如何在外部帳戶端設定連線。

### Google BigQuery （工作負載識別同盟）設定 {#wif-configuration}

設定Google Cloud Platform設定前，您需要下列值：

- AWS帳戶ID
  - 請聯絡您的Adobe代表以取得此值。
- AWS IAM角色名稱
  - AWS IAM角色名稱遵循後續格式： `arn:aws:iam::<ADOBE_AWS_ACCOUNT_ID>:role/fac-<CUSTOMER_IMS_ORG_ID>`

在Google Cloud Console的&#x200B;**IAM與管理員區段**&#x200B;中，建立&#x200B;**工作負載識別集區**。 這可讓您組織和管理外部身分。

Select **新增提供者**&#x200B;以建立身分提供者。 這會透過提供提供提供者的相關中繼資料，設定Google雲端中的身分提供者與工作者身分集區之間的單向信任。

![在Google Cloud中，[新增提供者]按鈕會醒目提示。](/help/connections/assets/home/select-add-provider.png)

建立提供者時，您需要提供下列資訊：

| 欄位 | 說明 |
| ----- | ----------- |
| 名稱 | 「工作負載識別集區」提供者的名稱。 |
| ID | 系統會自動產生提供者的ID。 |
| AWS帳戶ID | 先前提供的AWS帳戶ID。 |
| 啟用的提供者 | 決定提供者已啟用或已停用的布林值。 |
| 屬性對應 | 要與角色比對的對應。 此資訊已存在。 |

建立提供者之後，您需要建立IAM原則，讓工作負載識別集區識別模擬服務帳戶。 Select **授予存取權**&#x200B;以開啟[授予存取權給服務帳戶]對話方塊。

在對話方塊中，選取&#x200B;**使用服務帳戶模擬**&#x200B;授與存取權。 在&#x200B;**Select主體**&#x200B;區段中，您需要建立屬性對應。

Select **aws_role**&#x200B;並將`arn:aws:sts::AWSAccountID:assumed-role/AWSRoleName`新增為值，以先前提供的值取代`AWSAccountID`和`AWSRoleName`。

![顯示[授與存取權]對話方塊。](/help/connections/assets/home/aws-role.png)

在授與服務帳戶的存取權後，請下載使用者端程式庫設定。

![顯示下載程式庫組態的位置。](/help/connections/assets/home/download-config.png)

下載使用者端程式庫設定後，您現在可以使用同盟對象設定來設定WIF連線。

### Google BigQuery [!DNL Apigee]閘道支援 {#apigee}

您可以使用Google Cloud的原生API管理平台[!DNL Apigee]，將您的API呼叫代理至Google BigQuery。

您必須先在[!DNL Apigee] UI中建立Proxy。 在Google Cloud中，移至&#x200B;**Apigee**，接著移至&#x200B;**Proxy開發**、**API代理伺服器**&#x200B;和&#x200B;**建立**，以顯示&#x200B;**建立Proxy**&#x200B;面板。 在面板上，您可以填入下列詳細資訊：

![顯示Apigee Proxy建立畫面。](/help/connections/assets/home/create-proxy-apigee.png)

| 詳細資料 | 說明 |
| ------- | ----------- |
| 代理主機範本 | 您要建立的Proxy型別。 針對此使用案例，您應該選取&#x200B;**反向Proxy （最常見）**。 |
| Proxy名稱 | 您的Proxy名稱。 這個值&#x200B;**只能**&#x200B;包含英數字元、破折號(`-`)或底線(`_`)。 |
| 基底路徑 | 顯示API Proxy主機位址的URI片段。 此基底路徑以Proxy名稱為基礎，且&#x200B;**必須**&#x200B;是唯一的。 |
| 說明 | API Proxy的選擇性說明。 |
| 目標 | API Proxy叫用的後端服務的URL （包括HTTP或HTTPS）。 |

針對同盟對象構成，為Google BigQuery聯結器使用的&#x200B;**每個**&#x200B;端點建立Proxy端點規則，如下所示：

| 基底路徑 | 目標端點 | 說明 |
| --------- | --------------- | ----------- |
| `/bigquery` | `https://bigquery.googleapis.com/bigquery` | Google BigQuery的主要端點。 此端點用於取得資料，例如查詢和清單表格。 |
| `/token` | `https://oauth2.googleapis.com/token` | 此端點用於服務帳戶驗證。 |
| `/storage` | `https://storage.googleapis.com/storage` | 此儲存端點用於刪除暫時的大量載入檔案。 |
| `/upload` | `https://storage.googleapis.com/upload` | 此儲存端點用於大量載入檔案。 |
| `/v1/token` | `https://sts.googleapis.com/v1/token` | 此端點用於工作負荷識別同盟(WIF)流程以取得權杖。 |
| `/v1/projects` | `https://iamcredentials.googleapis.com/v1/projects` | 此端點用於模擬工作負載平衡器識別同盟(WIF)流程中的服務帳戶。 |

建立Proxy後，您就可以用它來連線同盟對象構成。 部署Proxy後，當您在&#x200B;**管理員**&#x200B;區段中選取&#x200B;**環境**&#x200B;並接著選取&#x200B;**群組**，就可以在&#x200B;**主機名稱**&#x200B;下方找到您Proxy的完整URL。
