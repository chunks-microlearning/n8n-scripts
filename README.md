# n8n Workflows

These are the [n8n](https://n8n.io/) workflow automations used by Chunks. Import them into your n8n instance and configure the credential/environment placeholders described below.

## Workflows

### story-generation.json

End-to-end story creation pipeline triggered via Slack. A `/generate-suggestions` slash command asks an AI (OpenAI) to propose story ideas based on existing content. Suggestions are posted to Slack with interactive buttons — when a team member selects one, the workflow:

1. Generates the full story content (chapters, descriptions, tags) using OpenAI
2. Synthesises chapter audio via Minimax TTS
3. Transcribes audio with ElevenLabs and generates SRT/LRC subtitle files
4. Uploads audio and subtitle files to Cloudflare R2
5. Saves the completed story document to Firestore
6. Posts a completion summary to Slack

Also supports a `/generate-story` command for creating a story from a custom topic, and handles Slack thread replies for follow-up requests.

### character-card-generation.json

Manually triggered workflow that generates character cards for historical figures mentioned in stories. It:

1. Fetches all published stories, existing character cards, and story packs from Firestore
2. Sends the content to Claude (Anthropic API) to identify historical figures and generate card data
3. Creates new character card documents in Firestore (as drafts)
4. Links characters back to their related stories and story packs
5. Posts a summary to Slack

### daily-layout-generation-fixed.json

Scheduled workflow (runs every 24 hours) that curates the app's home screen layout. It:

1. Fetches published stories, story packs, and character cards from Firestore in parallel
2. Sends a content summary to Claude to generate a layout with banners, grids, lists, and carousels
3. Upserts the generated layout document in Firestore

Errors are reported to Slack.

### story-pack-recommendations.json

Manually triggered workflow that recommends new story pack groupings. It:

1. Fetches stories, existing packs, categories, and character cards from Firestore
2. Sends a compact content summary to Claude to suggest themed collections (minimum 3 stories each)
3. Creates new story pack documents in Firestore (as drafts)
4. Links packs back to their stories and character cards
5. Posts a summary to Slack

### story-request-notification.json

Simple webhook-triggered workflow. When a user submits a story request through the app, it posts a formatted notification to Slack with the request title, description, submitter, and any reference URLs.

## Setup

### Prerequisites

- An [n8n](https://n8n.io/) instance (self-hosted or cloud)
- Firebase/Firestore project
- Slack workspace with a bot token
- OpenAI API key
- Anthropic API key (for Claude-powered workflows)
- Cloudflare R2 bucket (S3-compatible)
- Minimax API key (for TTS)
- ElevenLabs API key (for transcription)

### Configuration

After importing a workflow, replace the following placeholders with your actual values:

| Placeholder | Description |
|---|---|
| `YOUR_GOOGLE_SERVICE_ACCOUNT_CREDENTIAL_ID` | n8n credential ID for your Google Service Account |
| `YOUR_SLACK_CREDENTIAL_ID` | n8n credential ID for your Slack bot |
| `YOUR_OPENAI_CREDENTIAL_ID` | n8n credential ID for OpenAI |
| `YOUR_S3_CREDENTIAL_ID` | n8n credential ID for your R2/S3 bucket |
| `YOUR_ELEVENLABS_CREDENTIAL_ID` | n8n credential ID for ElevenLabs |
| `YOUR_HTTP_HEADER_AUTH_CREDENTIAL_ID` | n8n credential ID for Minimax header auth |
| `YOUR_MINIMAX_CREDENTIAL_ID` | n8n credential ID for Minimax API |
| `YOUR_FIREBASE_PROJECT_ID` | Your Firebase project ID |
| `YOUR_SLACK_CHANNEL_ID` | Slack channel ID for notifications |
| `YOUR_N8N_INSTANCE_ID` | Your n8n instance ID |
| `YOUR_WEBHOOK_UUID` | UUID for webhook endpoints |
| `YOUR_LAYOUT_DOCUMENT_ID` | Firestore document ID for the layout |
| `YOUR_MINIMAX_VOICE_ID` | Minimax TTS voice ID |
| `YOUR_R2_BUCKET_NAME` | Cloudflare R2 bucket name |
| `YOUR_CDN_DOMAIN` | CDN domain serving R2 assets |
| `YOUR_MIDDLEWARE_DOMAIN` | Domain of the Chunks middleware API |
