# Danıştay Web Scraper - n8n Workflow

This project is an n8n workflow collection that automatically scrapes decisions from the Republic of Turkey Council of State (Danıştay), converts them to PDF format, and stores them in MongoDB. It includes an AI-powered error handler subworkflow for error management.

## 📋 Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Workflow Details](#workflow-details)
- [Database Schema](#database-schema)
- [Troubleshooting](#troubleshooting)
- [Security](#security)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

- **Automatic Decision Scraping**: Automatically detects new decisions from the Danıştay API
- **PDF Conversion**: Converts HTML content to PDF format using browserless
- **MongoDB Integration**: Stores decisions and metadata in MongoDB
- **AI-Powered Error Management**: Error analysis and solution suggestions using Gemini AI
- **Email Notifications**: Automatic email notifications for critical errors
- **Docker Support**: All services can be easily run with Docker Compose
- **Page Management**: Resumes from where it left off, prevents duplicate records

## 🔧 Requirements

- Docker and Docker Compose
- Minimum 4GB RAM (8GB recommended)
- 10GB+ disk space (for PDFs)
- Internet connection (for accessing Danıştay API)
- **n8n Version**: 1.121.3 or compatible

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/aozberkk/danistay-web-scraper-n8n.git
cd danistay-web-scraper-n8n
```

### 2. Prepare Environment File

```bash
cp .env.example .env
```

Edit the `.env` file and enter the required values:

```env
# n8n Encryption Key (minimum 32 characters)
N8N_ENCRYPTION_KEY=your-super-secret-encryption-key-min-32-chars

# Gemini API Key (for Error Handler)
GEMINI_API_KEY=your-gemini-api-key

# Email Notifications
ALERT_TO_EMAIL=your-email@example.com
ALERT_FROM_EMAIL=noreply@example.com

# n8n User Credentials
N8N_USER=admin
N8N_PASSWORD=secure-password-here
```

**Important**: Generate a strong random string for `N8N_ENCRYPTION_KEY`:
```bash
# Linux/Mac
openssl rand -base64 32

# Windows PowerShell
-join ((65..90) + (97..122) + (48..57) | Get-Random -Count 32 | % {[char]$_})
```

### 3. Start Docker Services

```bash
docker-compose up -d
```

This command starts the following services:
- **MongoDB** (Port 27017)
- **Browserless** (Port 3000) - For PDF conversion
- **n8n** (Port 5678) - Workflow engine (Version 1.121.3)

### 4. Verify Services are Ready

```bash
# MongoDB
docker exec danistay-mongodb mongosh --eval "db.adminCommand('ping')"

# Browserless
curl http://localhost:3000/

# n8n
curl http://localhost:5678/
```

### 5. Access n8n UI

Open the following address in your browser:
```
http://localhost:5678
```

Login with the `N8N_USER` and `N8N_PASSWORD` specified in your `.env` file.

## ⚙️ Configuration

### Import Workflows in n8n

1. Go to the **Workflows** tab in n8n UI
2. Click **Import from File**
3. Import the following files in order:
   - `workflows/Error Handler Subworkflow.json` (IMPORT THIS FIRST!)
   - `workflows/Danistay Scraper - Error Fixed-Updated.json`

**Important**: You must import the Error Handler Subworkflow first because the main workflow calls it.

### Configure MongoDB Credentials

1. Go to the **Credentials** tab in n8n UI
2. Click **Add Credential** → **MongoDB**
3. Enter the following information:
   - **Name**: `MongoDB account` (this name is used in workflows)
   - **Connection String**: `mongodb://mongodb:27017/danistay_db`
   - **Database**: `danistay_db`

### Configure SMTP Credentials (For Email Notifications)

1. Go to **Credentials** → **Add Credential** → **SMTP**
2. Enter your SMTP server information:
   - **Host**: `smtp.gmail.com` (or your SMTP server)
   - **Port**: `587` (or `465` for SSL)
   - **User**: Your SMTP username
   - **Password**: Your SMTP password (use App Password for Gmail)
   - **Name**: `SMTP account` (this name is used in workflows)

### MongoDB Initial Data (Seed)

Create an initial record in MongoDB for the workflow to function properly:

```bash
docker exec -it danistay-mongodb mongosh danistay_db

# In MongoDB shell:
db.generalResumeParams.insertOne({
  "DocType": "danistay",
  "begin_page": 1
})
```

### Activate the Workflow

1. Open the **Danistay Scraper - Error Fixed-Updated** workflow
2. Toggle **Active** in the top right
3. The workflow will start running automatically (cron: every 50 minutes)

## 📖 Usage

### Automatic Operation

When the workflow is active:
- Runs automatically every 50 minutes
- Detects new decisions
- Downloads HTML content
- Converts to PDF
- Saves to MongoDB

### Manual Execution

1. Open the workflow in n8n UI
2. Click **Execute Workflow**
3. Monitor execution logs

### Access PDF Files

PDFs are stored in:
```
./data/stateCouncil/pdf/{stateCouncilId}.pdf
```

To access from outside the Docker container:
```bash
ls -la ./data/stateCouncil/pdf/
```

## 🔄 Workflow Details

### 1. Danistay Scraper - Error Fixed-Updated

**Main Workflow** - Scrapes and processes Danıştay decisions.

**Flow:**
1. **Schedule Trigger**: Triggers every 50 minutes (`0 */50 * * * *`)
2. **DB Check for Begin Page**: Retrieves the last processed page from MongoDB
3. **Setting Parameters**: Prepares search parameters (year rotation, keyword rotation)
4. **Http Request for List**: Fetches decision list from Danıştay API
5. **Response Parser**: Parses API response, extracts metadata
6. **DB Check for Existing Ids**: Checks existing records
7. **Compare IDs**: Filters new decisions
8. **Loop Over Items**: For each new decision:
   - **HTTP Get HTML Document**: Downloads HTML content
   - **Process HTML & Prepare PDF**: Cleans HTML, prepares PDF request
   - **HTTP Convert to PDF**: Converts to PDF using browserless
   - **Save to PDF**: Saves PDF to disk
   - **Insert to MongoDB**: Saves metadata to database
9. **Update Page Counter**: Updates page counter

**Error Management:**
- Error checking at every critical node
- On error, **Error Handler Subworkflow** is called
- Error is logged to MongoDB, analyzed by AI, and email is sent

### 2. Error Handler Subworkflow

**Subworkflow** - Catches, analyzes, and reports errors.

**Flow:**
1. **Error Data Preparation**: Prepares error data, generates error ID
2. **Gemini AI: Analyze Error**: Performs error analysis using Gemini AI
3. **Parse AI Response**: Parses AI response
4. **MongoDB: Insert Error Log**: Saves error to database
5. **Prepare Email**: Prepares email content
6. **Send Email**: Sends email
7. **MongoDB: Update Mail Status**: Updates email status

**Error Types:**
- `CONTENT_NOT_FOUND` (404)
- `ACCESS_FORBIDDEN` (403)
- `AUTHENTICATION_FAILED` (401)
- `SERVER_ERROR` (500)
- `SERVICE_UNAVAILABLE` (503)
- `TIMEOUT_ERROR`
- `NETWORK_ERROR`
- `PARSE_ERROR`
- `DATABASE_ERROR`

## 🗄️ Database Schema

### `generalResumeParams` Collection

Used for page management:

```javascript
{
  "DocType": "danistay",
  "begin_page": 1  // Last processed page number
}
```

### `decisions` Collection

Decision records:

```javascript
{
  "index": "gsi_danistay_alias",
  "type": "_doc",
  "DocType": "danistay",
  "User": "scrapy",
  "language": "turkce",
  "Status": -1,
  "Searchable": true,
  "chamber": "4. Daire",
  "baseNo": 3777,
  "baseNoDate": 2025,
  "id": "multipage_danistay_1173216600",
  "decisionNo": 4587,
  "decisionNoDate": 2025,
  "decisionDate": 1734567890,  // Unix timestamp
  "filePath": "stateCouncil/pdf/1173216600.pdf",
  "CommitDesc": "2025/3777 E. , 2025/4587 K. - 4. Daire - 15.12.2024",
  "DocName": "multipage_danistay_1173216600",
  "fileName": "1173216600.pdf",
  "RDate": "2024-12-15T10:30:00.000Z",  // ISO string
  "Date": 1734265800,  // Unix timestamp
  "Category": "4. Daire",
  "stateCouncilId": 1173216600,
  "documentHash": "abc123def456",  // Content hash
  "pdfDownloaded": true
}
```

### `error_logs` Collection

Error records:

```javascript
{
  "errorId": "ERR_20241215T103045_a1b2c3",
  "timestamp": "2024-12-15T10:30:45.000Z",
  "workflowName": "Danistay Scraper - Error Fixed-Updated",
  "workflowExecutionId": "12345",
  "nodeName": "HTTP Convert to PDF",
  "errorType": "CONTENT_NOT_FOUND",
  "errorMessage": "404 - Not Found",
  "errorStack": "...",
  "httpStatus": 404,
  "stateCouncilId": 1173216600,
  "affectedData": {
    "chamber": "4. Daire",
    "baseNo": 3777,
    "decisionNo": 4587,
    "filePath": "stateCouncil/pdf/1173216600.pdf"
  },
  "aiAnalysis": {
    "analyzed": true,
    "analyzedAt": "2024-12-15T10:31:00.000Z",
    "rootCause": "Content not found...",
    "solution": "Step-by-step solution...",
    "technicalDetails": "Technical details...",
    "preventiveMeasures": "Preventive measures...",
    "severity": "HIGH",
    "urgency": "MEDIUM"
  },
  "mailSent": true,
  "mailSentAt": "2024-12-15T10:31:30.000Z",
  "resolved": false,
  "resolvedAt": null,
  "resolvedBy": null,
  "notes": ""
}
```

## 🔍 Troubleshooting

### MongoDB Connection Error

**Issue**: `MongoNetworkError: connect ECONNREFUSED`

**Solution**:
```bash
# Check if MongoDB container is running
docker ps | grep mongodb

# Check MongoDB logs
docker logs danistay-mongodb

# Restart container
docker-compose restart mongodb
```

### Browserless Connection Error

**Issue**: `Error: connect ECONNREFUSED browserless:3000`

**Solution**:
```bash
# Check if Browserless container is running
docker ps | grep browserless

# Check Browserless logs
docker logs danistay-browserless

# Restart container
docker-compose restart browserless
```

### Gemini API Key Error

**Issue**: `401 Unauthorized` or `403 Forbidden`

**Solution**:
1. Check `GEMINI_API_KEY` value in `.env` file
2. Ensure API key is valid: https://makersuite.google.com/app/apikey
3. Restart n8n container: `docker-compose restart n8n`

### Email Not Sending

**Issue**: SMTP error

**Solution**:
1. Check SMTP credentials in n8n
2. If using Gmail, use **App Password** (normal password won't work)
3. Ensure SMTP port is correct (587 or 465)

### PDF Not Generated

**Issue**: Browserless timeout or error

**Solution**:
```bash
# Check Browserless logs
docker logs danistay-browserless

# Restart Browserless container
docker-compose restart browserless

# Check disk space
df -h
```

### Workflow Not Running

**Issue**: Workflow is active but not running

**Solution**:
1. Open workflow in n8n UI
2. Check recent executions in **Executions** tab
3. If errors exist, check **Error Handler Subworkflow** logs
4. Check `error_logs` collection in MongoDB

## 🔒 Security

### Important Security Notes

1. **Don't Commit `.env` File**
   - `.env` file should be in `.gitignore`
   - Only `.env.example` should be committed

2. **N8N_ENCRYPTION_KEY**
   - Must be minimum 32 characters
   - Use a strong, random string
   - If you lose this key, all encrypted credentials in n8n become inaccessible

3. **API Keys and Credentials**
   - Don't share your Gemini API key
   - Keep SMTP credentials secure
   - MongoDB connection string should only be accessible on local network

4. **Docker Network**
   - Services run in `danistay-network` bridge network
   - Only services in this network can access each other
   - MongoDB port is only accessible from localhost (change in production)

5. **n8n Basic Auth**
   - Always use a strong password in production
   - Consider using HTTPS (with reverse proxy)

## 📊 Performance and Scaling

### Recommended Resources

- **CPU**: 2+ cores
- **RAM**: 4GB minimum, 8GB recommended
- **Disk**: 10GB+ (for PDFs)
- **Network**: Stable internet connection

### Optimization Tips

1. **Browserless Concurrent Sessions**: Set `MAX_CONCURRENT_SESSIONS` in `.env`
2. **MongoDB Indexing**: Create index for `stateCouncilId`:
   ```javascript
   db.decisions.createIndex({ "stateCouncilId": 1 })
   ```
3. **Cron Schedule**: Adjust workflow execution frequency according to your needs

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## 🙏 Acknowledgments

- [n8n](https://n8n.io) - Workflow automation platform (Version 1.121.3)
- [Browserless](https://www.browserless.io/) - Headless browser service
- [MongoDB](https://www.mongodb.com/) - Database
- [Google Gemini](https://gemini.google.com/) - AI analysis

## 📞 Support

For questions:
- GitHub Issues: [Issues](https://github.com/aozberkk/danistay-web-scraper-n8n/issues)
- Email: (if specified in GitHub profile)

---

**Note**: This workflow uses the official API of the Republic of Turkey Council of State. Please respect API usage terms and rate limits.
