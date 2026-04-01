# Contentstack Marketplace Setup Guide — Lucide React Icons

This guide walks through deploying the app and configuring it in the Contentstack Developer Hub.

## 1. Deploy to Contentstack Launch

### Upload the App

1. Go to **Contentstack Launch** and create a new project
2. Upload the project zip file (or connect the GitHub repo)
3. Configure deployment settings:

| Setting | Value |
|---|---|
| **Framework Preset** | Other |
| **Output Directory** | `./` |
| **Build Command** | `npm run build` |
| **Server Command** | `npm run start` |

4. Click **Deploy**

> **Important:** The Server Command (`npm run start`) is required. It runs an Express server that handles SPA routing and serves the RTE plugin bundle with the correct CORS headers.

### Note the Deploy URL

After deployment, note the URL (e.g. `https://marketplace-cf-lucide-react-icons.contentstackapps.com`). You'll need this for the next step.

## 2. Create the App in Developer Hub

1. Go to **Contentstack Developer Hub** → **Manage Apps** → **+ New App**
2. Set the app name to **Lucide React Icons** (or your preferred name)
3. Set **App Type** to **Stack**

### Hosting Settings

1. Select **Custom Hosting**
2. Enter your Launch deploy URL as the **App URL**

> **Critical:** The App URL must **NOT** have a trailing slash. Use `https://marketplace-cf-lucide-react-icons.contentstackapps.com`
>
> A trailing slash causes double-slash URLs (`//app-configuration`) which break routing.

## 3. Configure UI Locations

Add the following three UI locations:

### App Configuration

| Setting | Value |
|---|---|
| **Path** | `/app-configuration` |
| **Signed** | Off |
| **Enabled** | On |

This is the admin screen where you choose the icon name format (kebab-case, camelCase, PascalCase, or JSON).

### Custom Field

| Setting | Value |
|---|---|
| **Name** | Lucide Icon Picker |
| **Path** | `/custom-field` |
| **Signed** | Off |
| **Enabled** | On |
| **Data Type** | JSON |

This adds an icon picker widget that can be assigned to any JSON custom field on a content type. Editors can search, browse, and select from 1,000+ lucide-react icons.

### JSON RTE

| Setting | Value |
|---|---|
| **Name** | Insert Icon |
| **Path** | `/json-rte.js` |
| **Signed** | Off |
| **Enabled** | On |

This adds a toolbar button to JSON Rich Text Editor fields. Clicking it opens a modal icon picker that inserts the selected icon inline at the cursor position.

## 4. Install the App

1. Save the app configuration in Developer Hub
2. Go to **Marketplace** in your stack
3. Find **Lucide React Icons** and click **Install**
4. Once installed, click the **Configuration** tab
5. Choose your preferred **Icon Format** (kebab-case is the default)
6. Click **Save** in the Contentstack toolbar

## 5. Use the Custom Field

1. Go to your **Content Type** settings
2. Add a new field → choose **Custom** → select **Lucide Icon Picker**
3. The field's **Data Type** must be **JSON**
4. Save the content type
5. When editing an entry, the icon picker will appear for that field

## 6. Enable the JSON RTE Plugin on Fields

The JSON RTE toolbar plugin must be enabled per-field:

1. Go to your **Content Type** settings
2. Edit the JSON RTE field you want to enable the icon picker on
3. In the field properties, find the **Plugins** section
4. Enable **Insert Icon**
5. Save the content type

## 7. Frontend Integration

The custom field stores the icon name (or JSON object) in the format you chose during configuration. Your frontend needs to map that value back to a rendered icon.

See [FRONTEND_INTEGRATION.md](FRONTEND_INTEGRATION.md) for complete integration code including React/Next.js components.

> **This step is required.** Without frontend integration, the field value will just be a string like `"credit-card"` — it won't render as a visual icon.

## Architecture Overview

```
Contentstack Entry Editor
├── Custom Field → Browse/search icons, stores selected icon name
├── JSON RTE → Toolbar button inserts inline icon node at cursor
└── App Configuration → Choose icon name format (kebab/camel/pascal/JSON)

Your Server (Launch)
├── Express server (SPA fallback + static files)
└── /json-rte.js served with CORS headers for RTE plugin

Your Frontend
└── lucide-react → Renders icons from stored field values
```
