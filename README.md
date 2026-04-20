# School Weekly Planner — PWA

A Progressive Web App that reads your school's weekly email from Gmail, parses it with AI, and shows a clean dashboard. Installable on your phone's home screen like a native app.

## What it does
- Reads the targeted school email directly from your Gmail
- Extracts schedule, homework, learning topics, and reminders using Claude AI
- Shows a clean weekly dashboard
- Works offline (shows last cached summary)
- Installable on Android and iOS home screen

## Files
- `index.html` — the full app
- `manifest.json` — PWA metadata (name, icon, colors)
- `sw.js` — service worker for offline support

## One-time setup (15 minutes)

### 1. Host the app for free (Netlify — easiest)
1. Go to [netlify.com](https://netlify.com) and sign up free
2. Drag and drop this folder onto the Netlify dashboard
3. You'll get a URL like `https://your-app.netlify.app`

### 2. Create a Google Cloud project for Gmail access
1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a new project (name it anything)
3. Go to **APIs & Services → Library** → search "Gmail API" → Enable it
4. Go to **APIs & Services → OAuth consent screen**
   - Choose External, fill in your app name and email
   - Add scope: `https://www.googleapis.com/auth/gmail.readonly`
   - Add your Gmail as a test user
5. Go to **APIs & Services → Credentials → Create Credentials → OAuth 2.0 Client ID**
   - Application type: **Web application**
   - Authorized JavaScript origins: add your Netlify URL (e.g. `https://your-app.netlify.app`)
   - Authorized redirect URIs: same URL
6. Copy the **Client ID** (looks like `123456789.apps.googleusercontent.com`)

### 3. Get a Claude API key
1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Create an account → API Keys → Create key
3. Copy the key (starts with `sk-ant-`)

### 4. Open the app and enter details
1. Open your Netlify URL on your phone
2. Enter:
   - **Google Client ID** (from step 2)
   - **Claude API key** (from step 3)
   - **Sender email** (the school's email address)
   - **Subject keyword** (a word in the subject, e.g. "weekly")
3. Click **Sign in with Google** → authorize
4. Click **Save and get started**

### 5. Install on your phone
- **Android**: Chrome will show "Add to Home Screen" prompt, or tap the 3-dot menu → Add to Home Screen
- **iPhone**: Open in Safari → tap the Share button → Add to Home Screen

## How it works every week
Just open the app. It automatically detects if today's email hasn't been fetched yet and refreshes. Or tap the 🔄 button manually.

## Privacy
- Your Google Client ID, Claude API key, and email settings are stored only in your browser's localStorage — never sent to any server except Google and Anthropic.
- The app only reads Gmail, never modifies or deletes anything.
- Gmail access token expires after 1 hour (Google's limit); the app will prompt you to reconnect.
