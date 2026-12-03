# BMI 計算器

使用 Flask 製作的成人 BMI 網頁計算器。輸入身高（公分）和體重（公斤）後，頁面會顯示 BMI（小數點後一位）、體位分類與生活建議。也可選填姓名，讓健康建議顯示姓名；性別為選填，僅顯示於計算結果，不會影響 BMI 計算或儲存。

## 啟動

需安裝 Python 3.9 以上版本。在專案資料夾執行：

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

接著開啟 http://127.0.0.1:5000/ 。若 PowerShell 不允許啟用虛擬環境，也可以使用 `.\.venv\Scripts\python.exe -m pip install -r requirements.txt` 和 `.\.venv\Scripts\python.exe app.py`。

## 計算方式

BMI = 體重（公斤）÷ 身高（公尺）²。分類採臺灣成人體位參考標準：低於 18.5 為體重過輕、18.5 至未滿 24 為健康體位、24 至未滿 27 為體重過重、27 以上為肥胖。頁面以顯示至小數點後一位的 BMI 進行分類。

這只是成人體位參考，不能取代專業醫療評估，也不適用於兒童、青少年或孕婦。

執行測試：`python -m unittest discover -s tests`

## 部署到 Azure Web App

`.github/workflows/deploy-azure.yml` 在 `main` 分支的應用程式、測試或 workflow 異動時執行，也可以從 GitHub Actions 手動觸發。流程會在 Windows runner 上執行測試、下載官方 Python 3.14.8 可嵌入版本，將 Python 與相依套件部署到 `NTUSTweb00`（資源群組 `NTUSTlab2026`）的 `staging` slot。接著等待 GitHub `production` environment 的簽核，再使用 Azure CLI 將 `staging` 與 production slot 交換。站點透過 `web.config` 的 IIS HttpPlatformHandler 啟動 `serve.py`，以 Waitress 提供 Flask 服務。

此方法使用**隨部署包提供的 Python**，不依賴 Windows App Service 內建 Python 執行環境；HttpPlatformHandler 必須在目標站點可用。`NTUSTweb00` 目前是 Windows Web App，部署時會確認作業系統。

在 GitHub 儲存庫 **Settings → Secrets and variables → Actions** 確認：

- Repository secret `AZURE_CREDENTIALS`：Azure 服務主體的 `clientId`、`clientSecret`、`subscriptionId`、`tenantId` 組成的 JSON。此 Secret 已設定，不要把內容寫進程式碼。
- Repository variables `AZURE_WEBAPP_NAME` 和 `AZURE_RESOURCE_GROUP`：分別指定 Web App 名稱和資源群組。

請先建立 `staging` slot，並在 GitHub 儲存庫 **Settings → Environments** 建立 `staging` 和 `production` environment，為 `production` 設定 required reviewers。只有設定此保護規則後，交換步驟才會等待簽核；請確認儲存庫方案支援該規則。若使用 environment 專屬的 `AZURE_CREDENTIALS`，兩個 environment 的憑證必須指向同一個 Azure 訂閱。

請確認服務主體對 `NTUSTweb00` 及其 slot 具有部署和交換權限（例如該站點的 **Website Contributor**）。推送符合上述條件的 `main` 分支異動，或從 GitHub Actions 手動執行工作流程即可部署。

### PR 測試部署

`.github/workflows/deploy-azure-test.yml` 在以 `main` 為目標的 PR 開啟、更新、重新開啟或編輯時執行測試，並將 PR 與 `main` 的合併結果部署到同一 Web App 的 `test` slot，不會部署到正式環境。請先建立 `test` slot，並確認上述服務主體具有該 slot 的部署權限。所有 PR 共用此 slot，後續部署會覆蓋先前的測試版本。

單元測試通過後，流程會執行 SonarCloud 掃描；掃描失敗時不會部署。請先建立 SonarCloud 專案，並在 GitHub Actions 設定 repository secrets `SONAR_TOKEN`、`SONAR_PROJECTKEY` 和 `SONAR_ORGKEY`。掃描設定的 Python 版本為 3.12，單元測試及部署仍使用 Python 3.14。

為避免向外部 fork 提供 Azure 憑證，部署僅適用於來自同一儲存庫的 PR；請確保這些 PR 的提交者可信任，因為流程會執行 PR 程式碼並使用部署憑證。
