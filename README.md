# 📊 YouTube Video Comment Analyzer

An automated n8n workflow that analyzes YouTube video comments using AI and delivers insights via email in seconds.

## 🎯 What It Does

This workflow automatically:
- Monitors a Google Sheet for YouTube video IDs
- Fetches video metadata and up to 100 top comments
- Analyzes comments using GPT-4o-mini for sentiment and insights
- Generates a formatted HTML report with key findings
- Sends the analysis via email
- Updates the tracking sheet status

## ✨ Key Features

- **AI-Powered Analysis**: Sentiment breakdown, main themes, and actionable insights
- **Automated Workflow**: Set it and forget it - runs every minute
- **Rich Reports**: Beautiful HTML email reports with statistics and recommendations
- **Smart Filtering**: Only processes videos with "Pending" status
- **Comment Statistics**: Likes, replies, engagement metrics

## 🛠️ Setup Requirements

### API Credentials Needed:
1. **Google Sheets** - For tracking videos
2. **YouTube Data API v3** - For fetching video data and comments
3. **OpenAI API** - For AI analysis (GPT-4o-mini)
4. **Gmail OAuth2** - For sending email reports

### Google Sheet Structure:
Create a sheet with these columns:
| ID | Video Title | YouTube Video ID | Status |

Set Status to `Pending` to trigger analysis.

## 🚀 Usage

1. Import `Youtube-Video-Analyzer.json` into n8n
2. Configure all API credentials in the workflow nodes
3. Update the Google Sheet document ID in trigger and update nodes
4. Add your email address in the "Send Email" node
5. Activate the workflow
6. Add video IDs to your sheet with Status = "Pending"

## 📁 Repository Contents

- `Youtube-Video-Analyzer.json` - Complete n8n workflow
- `codes.ipynb` - Code snippets and examples
- `prompts.ipynb` - AI prompts used in the workflow

## 📝 Analysis Report Includes

- Total comments analyzed
- Average likes and replies
- Sentiment breakdown (positive/negative/neutral)
- Common viewer questions
- Key feedback points and suggestions
- Actionable insights for content improvement

## ⚙️ Configuration

You can adjust:
- `maxComment` variable (default: 100) in "Set Variables" node
- AI model (default: GPT-4o-mini)
- Comment ordering (default: relevance)
- Polling frequency (default: every minute)

---

Built with [n8n](https://n8n.io) - Workflow automation platform
