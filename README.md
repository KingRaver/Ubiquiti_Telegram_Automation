# UniFi Protect Telegram Webhook Service v2.1

A powerful FastAPI-based webhook service that forwards UniFi Protect security events to Telegram with intelligent routing, priority alerts, interactive buttons, and multi-location support.

## 🚀 What's New in v2.1

### ✨ Major New Features

- **🏢 Multi-Location Routing**: Send alerts to different Telegram chats based on camera location
- **⚡ Priority Alert System**: Critical alerts during after-hours with escalation
- **🎛️ Interactive Buttons**: Acknowledge, mark false alarms, and escalate alerts directly from Telegram
- **🔋 UPS/Power Monitoring**: Detect power outages and restoration events
- **📱 Emergency Management**: Separate emergency and management chat routing
- **⏰ Time-Based Intelligence**: Business hours awareness for priority calculation
- **🏷️ Smart Event Classification**: Automatic categorization of infrastructure vs security events

### 🔧 Enhanced Capabilities

- **Message Tracking**: Edit all alert messages across multiple chats when status changes
- **Webhook Management**: Automatic Telegram webhook setup for button callbacks
- **Advanced Filtering**: Enhanced camera and zone filtering with multiple modes
- **Better Error Handling**: Improved connection handling and retry logic
- **Comprehensive Logging**: Detailed logging for troubleshooting and monitoring

## 📋 Features Overview

- ✅ **Real-time Security Alerts**: Motion detection, person/vehicle detection via Telegram
- 🖼️ **Optional Snapshots**: Toggle image attachments to manage bandwidth/storage
- 🎯 **Smart Filtering**: 4 filter modes for cameras and zones
- 🔐 **Webhook Authentication**: Secret-based security for webhook endpoints
- 🚀 **Easy Railway Deployment**: GitHub integration with auto-deployment
- 📞 **Chat ID Discovery**: Built-in tool to find your Telegram chat IDs
- 🏥 **Health Check Endpoints**: Monitor service status and configuration
- 🧪 **Test Notifications**: Verify setup without triggering real events
- 🎛️ **Interactive Controls**: Acknowledge and manage alerts with buttons
- 🏢 **Multi-Location Support**: Route alerts to location-specific chats
- ⚡ **Priority Routing**: Emergency escalation and management notifications
- 🔋 **Infrastructure Monitoring**: UPS, power, and system status alerts

---

## 🚀 Quick Start Guide

### Step 1: Create Your Telegram Bot

1. Open Telegram and message [@BotFather](https://t.me/botfather)
2. Send `/newbot` command
3. Follow the prompts to name your bot
4. Save the bot token (format: `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`)
5. Send a message to your new bot to start a conversation

### Step 2: Set Up GitHub Repository

```bash
# Create a new repository on GitHub first, then clone it
git clone https://github.com/yourusername/unifi-protect-telegram.git
cd unifi-protect-telegram

# Copy all project files to this directory:
# - main.py
# - requirements.txt
# - .env.example
# - .gitignore
# - README.md

# Initialize git and push
git add .
git commit -m "Initial commit: UniFi Protect webhook service v2.1"
git push origin main
```

### Step 3: Deploy to Railway

1. Go to [Railway](https://railway.app) and sign up/login
2. Click **"New Project"**
3. Select **"Deploy from GitHub repo"**
4. Authenticate with GitHub if needed
5. Select your `unifi-protect-telegram` repository
6. Railway will automatically detect it's a Python app and deploy it

### Step 4: Basic Configuration in Railway

1. In Railway dashboard, click on your deployed service
2. Go to the **Variables** tab
3. Add the following **required** variables:

#### 🔑 Required Variables:

```env
TELEGRAM_BOT_TOKEN=your_bot_token_from_botfather
TELEGRAM_CHAT_ID=your_main_chat_id_here
```

#### 📡 UniFi Protect Variables (required for snapshots):

```env
UNIFI_PROTECT_HOST=192.168.1.1
UNIFI_PROTECT_USERNAME=your_username
UNIFI_PROTECT_PASSWORD=your_password
```

#### 🛡️ Security Variables:

```env
WEBHOOK_SECRET=your_random_secret_string
RAILWAY_PUBLIC_DOMAIN=your-app-name.up.railway.app
```

4. Click **"Deploy"** or **"Redeploy"** after adding variables

### Step 5: Discover Your Telegram Chat ID

1. Send a message to your bot on Telegram (any message)
2. Get your Railway app URL from the Railway dashboard
3. Visit: `https://your-app-name.up.railway.app/telegram/updates`
4. Find your `chat_id` in the JSON response
5. Go back to Railway → Variables
6. Update `TELEGRAM_CHAT_ID` with your chat ID
7. Update `RAILWAY_PUBLIC_DOMAIN` with your Railway domain (enables interactive buttons)
8. Redeploy the service

### Step 6: Configure UniFi Protect Webhook

1. Open your UniFi Protect web interface
2. Navigate to **Settings** → **Notifications**
3. Scroll down to find the **Webhook** section
4. Click **"Add Webhook"** or edit existing webhook
5. Configure webhook settings:
   - **URL**: `https://your-app-name.up.railway.app/webhook/unifi`
   - **Method**: `POST`
   - **Content Type**: `application/json`
6. If you set a `WEBHOOK_SECRET`, add a custom header:
   - Header Name: `x-webhook-secret`
   - Header Value: (your secret value)
7. Click **"Test"** to verify the webhook
8. Enable the webhook and save

### Step 7: Test Your Setup

1. Visit the test endpoint: `https://your-app-name.up.railway.app/test`
2. You should receive a test notification with interactive buttons in Telegram
3. Check the health endpoint: `https://your-app-name.up.railway.app/`
4. Try clicking the buttons in the test message to verify interactivity
5. Trigger a real motion event on one of your cameras
6. Verify you receive the alert with appropriate priority level

---

## ⚙️ Advanced Configuration

### 🏢 Multi-Location Setup

Route alerts to different Telegram chats based on camera location:

#### Create Location-Specific Chats

1. Create separate Telegram groups/channels for each location
2. Add your bot to each group as an admin
3. Send a message in each group
4. Use `/telegram/updates` endpoint to find each group's chat ID

#### Configure Location Routing

```env
# JSON format: {"location_name": "chat_id"}
LOCATION_CHAT_IDS={"festival": "-123456789", "warehouse": "-987654321", "casa": "-555666777"}

# Optional: Management and emergency chats
MANAGEMENT_CHAT_ID=-111222333
EMERGENCY_CHAT_ID=-444555666
```

### ⚡ Priority Alert System

Configure intelligent priority routing based on time and detection type:

```env
# Business hours (24-hour format)
BUSINESS_HOURS_START=8
BUSINESS_HOURS_END=18

# Critical hours (after-hours = higher priority)
CRITICAL_HOURS=0,1,2,3,4,5,22,23

# Detection types that trigger higher priority
CRITICAL_DETECTION_TYPES=Person,Vehicle

# Zones that are always critical
CRITICAL_ZONES=Entry Area,Perimeter,Main Gate
```

### 🎛️ Interactive Features

Enable interactive buttons and advanced features:

```env
# Enable interactive buttons (requires RAILWAY_PUBLIC_DOMAIN)
ENABLE_INTERACTIVE_BUTTONS=true

# Enable priority-based routing
ENABLE_PRIORITY_ROUTING=true

# Railway domain for webhook callbacks
RAILWAY_PUBLIC_DOMAIN=your-app-name.up.railway.app
```

### 🎯 Advanced Filtering

Configure sophisticated filtering rules:

```env
# Filter modes: all, cameras_only, zones_only, cameras_and_zones
FILTER_MODE=cameras_and_zones

# Specific cameras to monitor
ENABLED_CAMERAS=Kitchen Gate,Outside WH,LA

# Specific zones to monitor
ENABLED_ZONES=Zone 1,Entry Area,Perimeter
```

### 🖼️ Snapshot Configuration

Control image attachments:

```env
# Enable/disable snapshots
SEND_SNAPSHOTS=true

# UniFi Protect credentials (required for snapshots)
UNIFI_PROTECT_HOST=192.168.1.100
UNIFI_PROTECT_USERNAME=admin
UNIFI_PROTECT_PASSWORD=secure_password
```

---

## 📚 Complete Environment Variables Reference

### 🔑 Core Configuration

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `TELEGRAM_BOT_TOKEN` | ✅ | Bot token from @BotFather | `123456789:ABCdef...` |
| `TELEGRAM_CHAT_ID` | ✅ | Main "view all" chat ID | `123456789` |
| `WEBHOOK_SECRET` | ➡️ | Security secret for webhook | `my_secret_key_123` |

### 📡 UniFi Protect Integration

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `UNIFI_PROTECT_HOST` | 🖼️* | UniFi Protect IP/hostname | `192.168.1.100` |
| `UNIFI_PROTECT_USERNAME` | 🖼️* | UniFi Protect username | `admin` |
| `UNIFI_PROTECT_PASSWORD` | 🖼️* | UniFi Protect password | `secure_password` |
| `SEND_SNAPSHOTS` | ➡️ | Enable/disable images | `true` |

*Required only if snapshots enabled

### 🏢 Multi-Location Routing

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `LOCATION_CHAT_IDS` | ➡️ | Location-specific chat mapping (JSON) | `{"festival": "-123", "warehouse": "-456"}` |
| `EMERGENCY_CHAT_ID` | ➡️ | Emergency escalation chat | `-999888777` |
| `MANAGEMENT_CHAT_ID` | ➡️ | Management notifications chat | `-111222333` |

### ⚡ Priority & Time Configuration

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `BUSINESS_HOURS_START` | ➡️ | Business start hour (24h format) | `8` |
| `BUSINESS_HOURS_END` | ➡️ | Business end hour (24h format) | `18` |
| `CRITICAL_HOURS` | ➡️ | After-hours times (comma-separated) | `0,1,2,3,4,5,22,23` |
| `CRITICAL_DETECTION_TYPES` | ➡️ | High-priority detection types | `Person,Vehicle` |
| `CRITICAL_ZONES` | ➡️ | High-priority zones | `Entry Area,Perimeter` |

### 🎛️ Feature Toggles

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `ENABLE_INTERACTIVE_BUTTONS` | ➡️ | Enable Telegram button interactions | `true` |
| `ENABLE_PRIORITY_ROUTING` | ➡️ | Enable priority-based routing | `true` |
| `RAILWAY_PUBLIC_DOMAIN` | 🎛️** | Your Railway app domain | `myapp.up.railway.app` |

**Required for interactive buttons

### 🎯 Filtering Configuration

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `FILTER_MODE` | ➡️ | Filter strategy | `all`, `cameras_only`, `zones_only`, `cameras_and_zones` |
| `ENABLED_CAMERAS` | ➡️ | Monitored cameras (comma-separated) | `Kitchen Gate,Outside WH,LA` |
| `ENABLED_ZONES` | ➡️ | Monitored zones (comma-separated) | `Zone 1,Entry Area,Perimeter` |

### Legend
- ✅ **Required**: Must be set for basic functionality
- ➡️ **Optional**: Improves functionality when set
- 🖼️ **Snapshots**: Required only if `SEND_SNAPSHOTS=true`
- 🎛️ **Interactive**: Required only if `ENABLE_INTERACTIVE_BUTTONS=true`

---

## 🎯 Filtering Guide

The service supports intelligent filtering to control which alerts reach Telegram.

### Filter Modes

| Mode | Description | Use Case |
|------|-------------|----------|
| `all` | Send all alerts (default) | Monitor everything |
| `cameras_only` | Only cameras in `ENABLED_CAMERAS` | Monitor specific locations |
| `zones_only` | Only zones in `ENABLED_ZONES` | Monitor specific areas |
| `cameras_and_zones` | Both camera AND zone must match | Precise monitoring |

### Example Configurations

#### Monitor Everything (Default)
```env
FILTER_MODE=all
ENABLED_CAMERAS=
ENABLED_ZONES=
```

#### Monitor Specific Cameras Only
```env
FILTER_MODE=cameras_only
ENABLED_CAMERAS=Kitchen Gate,Outside WH,LA
ENABLED_ZONES=
```

#### Monitor Specific Zones on Any Camera
```env
FILTER_MODE=zones_only
ENABLED_CAMERAS=
ENABLED_ZONES=Entry Area,Perimeter,Loading Zone
```

#### Monitor Specific Zones on Specific Cameras
```env
FILTER_MODE=cameras_and_zones
ENABLED_CAMERAS=Kitchen Gate,Outside WH
ENABLED_ZONES=Entry Area,Zone 1
```

#### Disable Snapshots to Save Bandwidth
```env
SEND_SNAPSHOTS=false
```

### Important Filtering Notes

- Camera and zone names are **case-sensitive**
- Names must match **exactly** as they appear in UniFi Protect
- Use commas to separate multiple names (no spaces after commas)
- Empty lists mean "all" (e.g., empty `ENABLED_CAMERAS` = all cameras)
- Check exact names in UniFi Protect interface before configuring

---

## 🚨 Priority Alert System

### How Priority Works

The system automatically calculates alert priority based on:

1. **Time of Day**: After-hours events get higher priority
2. **Detection Type**: Person detection is higher priority than motion
3. **Zone Type**: Critical zones (entries, perimeters) get higher priority
4. **Special Rules**: Person + after-hours = always critical

### Priority Levels

| Level | Icon | Description | Routing |
|-------|------|-------------|---------|
| **Critical** | 🔴 | Person after-hours, emergency events | All chats + emergency chat |
| **Warning** | 🟡 | Person during business hours, critical zones | All chats + management chat |
| **Info** | 🟢 | Regular motion, normal hours | Location + main chats |

### Alert Routing Rules

1. **Main Chat** (`TELEGRAM_CHAT_ID`): Receives ALL alerts
2. **Location Chat** (`LOCATION_CHAT_IDS`): Receives alerts from cameras in that location
3. **Management Chat** (`MANAGEMENT_CHAT_ID`): Receives ALL alerts if configured
4. **Emergency Chat** (`EMERGENCY_CHAT_ID`): Receives only CRITICAL alerts

### Example Priority Scenarios

- **🟢 Normal Motion** (Business hours, motion detection): Info level → Location + Main chats
- **🟡 Person Detection** (Business hours): Warning level → Location + Main + Management chats  
- **🔴 Person After Hours**: Critical level → Location + Main + Management + Emergency chats
- **🔴 UPS Power Outage**: Critical level → All chats (infrastructure event)

---

## 🎛️ Interactive Features

### Button Controls

Each alert includes interactive buttons when `ENABLE_INTERACTIVE_BUTTONS=true`:

| Button | Action | Result |
|--------|--------|--------|
| ✅ **Acknowledged** | Mark alert as seen | Updates all messages with acknowledgment |
| ❌ **False Alarm** | Report false positive | Updates all messages, helps improve filtering |
| 🚨 **Escalate** | Escalate to emergency | Sends escalation notice to emergency chat |
| 📸 **View Recording** | Open UniFi Protect | Direct link to event in UniFi interface |

### Message Tracking

- System tracks all messages sent for each event across multiple chats
- When button is clicked, ALL related messages are updated with the action
- Shows who performed the action and when
- Prevents duplicate responses and maintains consistency

### Setup Requirements

For interactive buttons to work:

1. Set `ENABLE_INTERACTIVE_BUTTONS=true`
2. Set `RAILWAY_PUBLIC_DOMAIN=your-app-name.up.railway.app`
3. Service automatically registers webhook with Telegram on startup
4. Buttons will appear on test and real alerts

---

## 🔋 Infrastructure Monitoring

### UPS/Power Event Detection

The service automatically detects and reports infrastructure events:

#### Supported Events

- **⚡ Power Outages**: When UPS activates due to power loss
- **🔋 Power Restoration**: When main power returns
- **⚙️ Firmware Updates**: Camera/system update notifications
- **🔌 Device Issues**: Hardware or connectivity problems

#### UPS Event Correlation

The system intelligently correlates device events to determine power status:

1. **First `device_issue` event** = Power Outage (UPS activated)
2. **Second `device_issue` event within 5 minutes** = Power Restored
3. **Events after 5+ minutes** = New outage cycle

#### Infrastructure Alert Format

```
🔴 CRITICAL ALERT 🔴

🏡 CASA MARMELADA
🔌 Device: UPS/Power System
⚡ Event: Power Event
🔴 Type: Infrastructure Alert
🕐 Time: 2024-01-15 23:45:12
🚨 Status: POWER OUTAGE - UPS Activated
```

### Device Mapping

Configure your infrastructure devices in the code:

```python
# Infrastructure device mapping (NVR, UPS, etc.)
INFRASTRUCTURE_MAPPING = {
    "nvr": "UPS/Power System",
    "switch": "Network Switch",
    "router": "Main Router"
}

# Infrastructure device locations  
INFRASTRUCTURE_LOCATIONS = {
    "nvr": "Casa Main Frame",
    "switch": "Network Closet", 
    "router": "Main Building"
}
```

---

## 🌐 API Endpoints

### Core Endpoints

#### `GET /`
Health check and configuration status endpoint.

**Response:**
```json
{
  "status": "online",
  "service": "UniFi Protect Telegram Webhook",
  "version": "2.1",
  "features": {
    "snapshots": true,
    "interactive_buttons": true,
    "priority_routing": true,
    "multi_location": true,
    "webhook_configured": true
  },
  "configuration": {
    "filter_mode": "all",
    "enabled_cameras": ["Kitchen Gate", "Outside WH"],
    "enabled_zones": "all",
    "locations": ["festival", "warehouse", "casa"]
  },
  "connectivity": {
    "telegram_configured": true,
    "unifi_configured": true,
    "emergency_chat": true,
    "management_chat": false
  },
  "message_tracking": {
    "tracked_events": 3,
    "total_messages": 12
  }
}
```

#### `POST /webhook/unifi`
Main webhook endpoint for receiving UniFi Protect events.

**Headers:**
- `x-webhook-secret`: (optional) Your webhook secret for authentication

**Body:** JSON payload from UniFi Protect

**Response:**
```json
{
  "status": "success",
  "message": "Alert sent to Telegram",
  "event_id": "507f1f77bcf86cd799439011",
  "camera": "Kitchen Gate",
  "location": "festival",
  "priority": "warning",
  "chats_notified": 3,
  "snapshot_sent": true,
  "interactive_buttons": true
}
```

### Testing Endpoints

#### `POST /test`
Send a test notification to verify all features.

**Response:**
```json
{
  "status": "success",
  "message": "Test notification sent to Telegram",
  "details": {
    "priority": "warning",
    "location": "festival",
    "chats_notified": 2,
    "interactive_buttons": true
  }
}
```

#### `GET /telegram/updates`
Discover your Telegram chat ID by viewing recent bot messages.

**Instructions:**
1. Send a message to your bot
2. Visit this endpoint  
3. Find your chat_id in the response

**Response:**
```json
{
  "instructions": "Send a message to your bot, then refresh this endpoint",
  "chat_ids": [
    {
      "chat_id": 123456789,
      "type": "private",
      "name": "john_doe"
    },
    {
      "chat_id": -987654321,
      "type": "group", 
      "name": "Security Team"
    }
  ],
  "full_response": { /* Full Telegram API response */ }
}
```

### Interactive Endpoints

#### `POST /telegram/callback`
Handles button clicks from Telegram interactive messages.

**Note:** This endpoint is automatically configured when `RAILWAY_PUBLIC_DOMAIN` is set.

---

## 🔧 Troubleshooting Guide

### 🚨 No Notifications Received

#### Check Railway Logs
1. Go to Railway dashboard
2. Click on your service
3. Click on "Deployments"
4. Click on the latest deployment
5. View logs in real-time

#### Verify Configuration
```bash
# Visit health endpoint
curl https://your-app-name.up.railway.app/

# Check for these values:
# "telegram_configured": true
# "unifi_configured": true
```

#### Test Telegram Integration
```bash
# Send test notification
curl -X POST https://your-app-name.up.railway.app/test
```

#### Verify UniFi Webhook
1. Check webhook is enabled in UniFi Protect
2. Test the webhook from UniFi Protect interface
3. Verify URL is correct: `https://your-app-name.up.railway.app/webhook/unifi`
4. Ensure method is **POST** (not GET)

### 🖼️ Snapshots Not Working

#### Quick Fix - Disable Temporarily
```env
SEND_SNAPSHOTS=false
```

#### Check UniFi Credentials
1. Verify `UNIFI_PROTECT_HOST` is reachable from internet
2. Test credentials in UniFi Protect web interface
3. Ensure user has camera viewing permissions

#### Network Accessibility
- Railway must reach your UniFi Protect host
- Local networks require port forwarding or VPN
- Check Railway logs for connection errors

### 🎛️ Interactive Buttons Not Working

#### Check Configuration
```env
ENABLE_INTERACTIVE_BUTTONS=true
RAILWAY_PUBLIC_DOMAIN=your-app-name.up.railway.app
```

#### Verify Webhook Registration
Check Railway logs for:
```
✅ Telegram webhook registered successfully
```

#### Test Button Response
1. Send test notification
2. Click any button
3. Check if message updates with action

### 🏢 Multi-Location Issues

#### Verify Chat ID Format
```env
# Correct format (JSON string)
LOCATION_CHAT_IDS={"festival": "-123456789", "warehouse": "-987654321"}

# Common mistake (missing quotes or brackets)
LOCATION_CHAT_IDS=festival: -123456789, warehouse: -987654321
```

#### Check Group Setup
1. Add bot to each location group as admin
2. Send a message in each group
3. Use `/telegram/updates` to verify chat IDs
4. Group chat IDs are negative numbers

### ⚡ Priority Alerts Not Working

#### Verify Time Configuration
```env
# Business hours (24-hour format)
BUSINESS_HOURS_START=8
BUSINESS_HOURS_END=18

# Critical hours (comma-separated)
CRITICAL_HOURS=0,1,2,3,4,5,22,23
```

#### Check Detection Types
```env
# Ensure detection types match UniFi Protect exactly
CRITICAL_DETECTION_TYPES=Person,Vehicle

# Common UniFi types: Person, Vehicle, Motion, Loitering
```

### 🎯 Filtering Problems

#### Check Exact Names
1. Camera and zone names are **case-sensitive**
2. Compare with UniFi Protect interface
3. No extra spaces in environment variables

#### Debug Filter Logic
Check Railway logs for messages like:
```
Alert filtered out - Camera: Kitchen Gate, Zones: ['Zone 1']
```

#### Test Filter Modes
```env
# Start with "all" mode to verify basic functionality
FILTER_MODE=all

# Then gradually add filtering
FILTER_MODE=cameras_only
ENABLED_CAMERAS=Kitchen Gate,Outside WH
```

### 🔋 Common Error Messages

#### Connection Errors
```
Error retrieving snapshot - Cannot connect to 192.168.1.100
```
**Solution:** Check if Railway can reach your local network

#### Authentication Errors  
```
Error retrieving snapshot - HTTP 401: Unauthorized
```
**Solution:** Verify UniFi Protect username and password

#### Telegram Errors
```
Error sending message to chat -123456789: 400 Bad Request
```
**Solution:** Verify chat ID and ensure bot is added to group

---

## 💰 Cost Analysis

### Railway Pricing (2025)
- **Hobby Plan**: $5/month (500 hours of usage)
- **Pro Plan**: $20/month (unlimited usage)

### Usage Estimate
This lightweight service should easily fit in the Hobby plan:
- **Typical Usage**: <50 hours/month
- **Estimated Cost**: ~$5/month or less

### Cost Comparison
- **Railway (Self-hosted)**: $5/month
- **Make.com**: $9-29/month  
- **n8n Cloud**: $20/month

**✅ Railway self-hosting is the most economical option**

---

## 🔧 Local Development

### Setup Development Environment

```bash
# Clone the repository
git clone https://github.com/yourusername/unifi-protect-telegram.git
cd unifi-protect-telegram

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On Mac/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Copy and configure environment
cp .env.example .env
# Edit .env with your values using your preferred editor
```

### Environment File Template

Create `.env` file with your configuration:

```env
# Core Configuration
TELEGRAM_BOT_TOKEN=your_bot_token_here
TELEGRAM_CHAT_ID=your_main_chat_id

# UniFi Protect (for snapshots)
UNIFI_PROTECT_HOST=192.168.1.100
UNIFI_PROTECT_USERNAME=admin
UNIFI_PROTECT_PASSWORD=your_password

# Security
WEBHOOK_SECRET=your_random_secret

# Features
SEND_SNAPSHOTS=true
ENABLE_INTERACTIVE_BUTTONS=true
ENABLE_PRIORITY_ROUTING=true

# Multi-Location (JSON format)
LOCATION_CHAT_IDS={"festival": "-123", "warehouse": "-456"}

# Priority Configuration
CRITICAL_HOURS=0,1,2,3,4,5,22,23
CRITICAL_DETECTION_TYPES=Person,Vehicle

# Filtering
FILTER_MODE=all
ENABLED_CAMERAS=
ENABLED_ZONES=
```

### Run Locally

```bash
# Run the development server
python main.py

# Or use uvicorn directly
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Visit `http://localhost:8000` to access the service locally.

### Testing Local Setup

1. **Health Check**: `http://localhost:8000/`
2. **Test Notification**: `curl -X POST http://localhost:8000/test`
3. **Chat ID Discovery**: `http://localhost:8000/telegram/updates`

---

## 🔐 Security Best Practices

### Environment Security
1. **Always use `WEBHOOK_SECRET`** to prevent unauthorized requests
2. **Use strong passwords** for UniFi Protect credentials  
3. **Keep Telegram bot token private** - never commit to git
4. **Railway environment variables are encrypted** at rest
5. **Never commit `.env` file** to version control

### Network Security  
1. **Use HTTPS** for all webhook URLs
2. **Limit UniFi Protect user permissions** to minimum required
3. **Consider VPN access** for local network integrations
4. **Monitor Railway logs** for suspicious activity

### Bot Security
1. **Limit bot permissions** in Telegram groups
2. **Use private groups** for sensitive alerts
3. **Regularly rotate** bot tokens and webhook secrets
4. **Monitor button interactions** for unauthorized usage

### Infrastructure Security
1. **Separate emergency contacts** from regular monitoring
2. **Test escalation procedures** regularly
3. **Backup configuration** in secure location
4. **Document recovery procedures** for outages

---

## 📈 Monitoring & Maintenance

### Regular Checks

#### Weekly
- [ ] Verify test notifications work
- [ ] Check Railway logs for errors
- [ ] Test interactive buttons functionality
- [ ] Confirm all location chats receive alerts

#### Monthly  
- [ ] Review filter effectiveness
- [ ] Update camera/zone mappings if needed
- [ ] Check Railway usage and costs
- [ ] Test emergency escalation procedures

#### Quarterly
- [ ] Rotate webhook secrets and bot tokens
- [ ] Review and update camera locations
- [ ] Audit chat memberships and permissions
- [ ] Update documentation with changes

### Performance Monitoring

#### Key Metrics
- **Message Delivery Success Rate**: >95%
- **Alert Response Time**: <30 seconds
- **Interactive Button Response**: <5 seconds
- **Railway Usage**: <400 hours/month for hobby plan

#### Log Analysis
Monitor Railway logs for:
- Connection failures to UniFi Protect
- Telegram API rate limits
- Webhook authentication failures
- Button interaction errors

---

## 🆘 Support & Community

### Getting Help

1. **Check this README** for comprehensive setup and troubleshooting
2. **Review Railway logs** for specific error messages
3. **Test with simple configuration** before adding advanced features
4. **Verify network connectivity** between Railway and your UniFi system

### Common Issues Database

#### Setup Issues
- Bot token format incorrect
- Chat ID discovery problems  
- Railway deployment failures
- UniFi webhook configuration

#### Runtime Issues
- Snapshot retrieval failures
- Button interaction problems
- Multi-location routing errors
- Priority calculation issues

### Reporting Issues

When reporting problems, include:
- Railway app logs (sanitize sensitive data)
- Environment variable configuration (remove secrets)
- UniFi Protect version and hardware
- Steps to reproduce the issue
- Expected vs actual behavior

---

## 📄 License

MIT License - Feel free to modify and use for your needs.

### Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Add comprehensive tests
4. Update documentation
5. Submit a pull request

---

## 🙏 Acknowledgments

Built for efficient, cost-effective security monitoring using:
- **FastAPI** for robust webhook handling
- **Railway** for simple, affordable deployment
- **Telegram Bot API** for reliable notifications
- **UniFi Protect** for professional security integration

**Version 2.1** represents a major evolution with enterprise-grade features while maintaining simplicity and affordability.
