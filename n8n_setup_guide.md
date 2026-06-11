# VEMS n8n Workflow — Setup Guide

## Step 1: Import the Workflow

1. Open your n8n instance (e.g., `http://localhost:5678`)
2. Go to **Workflows** → **Import from File**
3. Select `n8n_vems_expiry_alerts.json`
4. Click **Import**

---

## Step 2: Configure Credentials

You need to set up the following credentials in n8n (**Settings → Credentials → Add Credential**):

### A. Google API (Firestore)
1. Add credential type: **Google API** (OAuth2)
2. Scopes required:
   - `https://www.googleapis.com/auth/datastore`
   - `https://www.googleapis.com/auth/cloud-platform`
3. Connect your Google account with the Firebase project
4. Replace `REPLACE_WITH_YOUR_GOOGLE_CREDENTIAL_ID` in all 3 HTTP nodes

### B. SMTP (Email)
1. Add credential type: **SMTP**
2. Gmail example:
   - Host: `smtp.gmail.com`
   - Port: `587`
   - User: your Gmail
   - Password: App Password (not normal password)
3. Replace `REPLACE_WITH_YOUR_SMTP_CREDENTIAL_ID` in Email node

### C. Twilio Basic Auth (WhatsApp — Optional)
1. Add credential type: **HTTP Basic Auth**
   - Username: Your Twilio Account SID
   - Password: Your Twilio Auth Token
2. Replace `REPLACE_WITH_YOUR_TWILIO_CREDENTIAL_ID` in WhatsApp node
3. If not using WhatsApp → **disable the node** (right-click → Disable)

### D. Telegram Bot API (Optional)
1. Create a bot via [@BotFather](https://t.me/BotFather) → `/newbot`
2. Copy the Bot Token
3. Add credential type: **Telegram API**
4. Replace `REPLACE_WITH_YOUR_TELEGRAM_CREDENTIAL_ID` in Telegram node
5. If not using Telegram → **disable the node** (right-click → Disable)

---

## Step 3: Update the Config Node

Open the **Set Config** node and update these values:

| Field | Value |
|-------|-------|
| `firebaseProjectId` | Your Firebase project ID (e.g., `vems-abc123`) |
| `adminEmail` | Email to receive alerts |
| `senderEmail` | Email to send FROM |
| `twilioAccountSid` | From Twilio dashboard |
| `twilioFromWhatsApp` | Twilio WhatsApp sandbox number |
| `adminWhatsApp` | Your WhatsApp number (format: `whatsapp:+91XXXXXXXXXX`) |
| `telegramChatId` | Your Telegram chat/group ID |

---

## Step 4: Create the Firestore `alerts` Collection

In Firebase Console:
1. Go to **Firestore Database**
2. Create a collection named **`alerts`**
3. No need to add any documents — the workflow creates them automatically

The `alerts` collection will store:
| Field | Type | Description |
|-------|------|-------------|
| `vehicleNumber` | string | Vehicle registration number |
| `driverName` | string | Driver name |
| `mobileNumber` | string | Driver mobile |
| `documentType` | string | e.g., Insurance, Permit |
| `documentField` | string | Firestore field name |
| `expiryDate` | string | YYYY-MM-DD format |
| `alertDate` | string | Date alert was sent |
| `daysRemaining` | number | Days until expiry |
| `alertPeriod` | string | `30days`, `15days`, `7days`, `expired` |
| `status` | string | `Upcoming` or `Expired` |
| `dedupeKey` | string | Unique alert identifier |
| `notificationSent` | boolean | Always `true` |
| `createdAt` | timestamp | When alert was stored |

---

## Step 5: Ensure Vehicles Collection Has Correct Field Names

Your `vehicles` collection documents must have these exact fields:

| Field | Type |
|-------|------|
| `vehicleNumber` | string |
| `driverName` | string |
| `mobileNumber` | string |
| `insuranceExpiryDate` | timestamp or ISO date string |
| `licenseExpiryDate` | timestamp or ISO date string |
| `permitExpiryDate` | timestamp or ISO date string |
| `pollutionExpiryDate` | timestamp or ISO date string |
| `registrationExpiryDate` | timestamp or ISO date string |

---

## Step 6: Test the Workflow

1. Click **Execute Workflow** (manual run)
2. Watch the execution flow in the canvas
3. Check the execution log for `[VEMS]` messages
4. Verify that:
   - Vehicles are fetched correctly
   - Alerts are calculated
   - Emails/WhatsApp/Telegram messages are sent
   - Alert records appear in the `alerts` Firestore collection

**To test deduplication**: Run the workflow twice — the second run should skip already-sent alerts.

---

## Step 7: Activate the Workflow

1. Toggle the **Active** switch in the top-right corner
2. The workflow will now run automatically every day at **9:00 AM**

---

## Alert Rules Summary

| Days Remaining | Alert Period Key | Sent |
|---------------|-----------------|------|
| Exactly 30 days | `30days` | Once |
| Exactly 15 days | `15days` | Once |
| Exactly 7 days  | `7days`  | Once |
| 0 or less (expired) | `expired_YYYY-MM-DD` | Daily |

---

## Dashboard Queries (for VEMS UI)

Add these Firestore queries to your dashboard:

```javascript
// Documents expiring in next 7 days
db.collection('vehicles').where('insuranceExpiryDate', '<=', date7DaysFromNow)

// Alert history
db.collection('alerts').orderBy('createdAt', 'desc').limit(50)

// Expired documents
db.collection('alerts').where('status', '==', 'Expired').orderBy('alertDate', 'desc')
```

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `403 Forbidden` on Firestore | Check Google credential scopes |
| Email not sending | Check SMTP credentials and sender email |
| Duplicate alerts still sent | Verify `alerts` collection is being written |
| WhatsApp not delivered | Enable WhatsApp sandbox in Twilio |
| Telegram message fails | Check bot is added to the chat/group |
