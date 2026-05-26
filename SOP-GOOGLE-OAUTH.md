# Standard Operating Procedure (SOP): Google Cloud OAuth Application Setup

**Document Version:** 1.0.0  
**Target Platform:** Google Cloud Console (APIs & Services)  
**Objective:** Register and configure an external OAuth 2.0 application for twin.ai to integrate with user Google Drive and Sheets data.

---

## Prerequisites
- A Google Workspace or standard Google account with access to Google Cloud Console.
- Twin Asset Kit: High-resolution logo (512x512px), official branding color hex codes, and production redirect URLs.

---

## Execution Steps

### 1. Project Initialization
1. Navigate to the [Google Cloud Console](https://console.cloud.google.com/).
2. Click the project dropdown in the top navigation bar and select **New Project**.
3. Set the **Project Name** to `Twin-Production-Integrations` and click **Create**.

### 2. Configure the OAuth Consent Screen
1. In the left-hand sidebar, navigate to **APIs & Services** > **OAuth consent screen**.
2. Select **User Type**: 
   - Choose **External** (allowing any user with a Google account to connect their agents). Click **Create**.
3. Fill out the **App Information**:
   - **App name:** `Twin AI Business Builder`
   - **User support email:** `support@twin.ai`
   - **App logo:** Upload the official `twin-logo.png` asset.
4. Fill out the **App Domain Schema**:
   - **Application home page:** `https://twin.ai`
   - **Application privacy policy link:** `https://twin.ai/privacy`
   - **Application terms of service link:** `https://twin.ai/terms`
5. Click **Save and Continue**.

### 3. Define Scope Permissions
1. In the **Scopes** phase, click **Add or Remove Scopes**.
2. Filter and explicitly select the minimum viable scopes required for business automation:
   - `.../auth/spreadsheets` (Read/write access to Google Sheets)
   - `.../auth/drive.readonly` (View files in Google Drive)
3. Scroll to the bottom and click **Update**, then **Save and Continue**.

### 4. Setup Test Environment (Audience)
1. Under **Test users**, click **Add Users**.
2. Input target testing accounts (e.g., `test-agent-01@gmail.com`). 
3. Click **Save and Continue**, then click **Back to Dashboard**.

### 5. Generate Client Credentials
1. Navigate to the **Credentials** tab in the left sidebar.
2. Click **+ Create Credentials** at the top and select **OAuth client ID**.
3. Set **Application type** to `Web application`.
4. In the **Authorized redirect URIs** section, click **Add URI** and input:
   - `https://api.twin.ai/oauth/callback/google`
5. Click **Create**.
6. **Data Recording:** Copy the generated `Client ID` and `Client Secret` directly into the Master Integration Spreadsheet. Ensure the Client Secret is marked secure immediately.
