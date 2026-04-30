# 📰 ➡️ 🎙️ Blog to Podcast Agent

> Transform any blog post into a fully voiced podcast episode using the power of AI — in just a few clicks.

Have you ever come across a long blog post and wished you could just listen to it instead of reading it? That's exactly what this app does. You paste a blog URL, and within seconds the app scrapes the content, uses GPT-4o to write a clean conversational summary, and then converts that summary into real human-sounding audio using ElevenLabs. The result is a downloadable MP3 podcast episode — generated entirely by AI.

This project is built with Streamlit, making it easy to run locally or deploy to the cloud with zero frontend experience required.

---

## 🧠 How It Works — Step by Step

Understanding the flow of the app helps you get the most out of it. Here's exactly what happens when you click "Generate Podcast":

### Step 1 — Blog Scraping with Firecrawl
The app takes the URL you provide and sends it to **Firecrawl**, a powerful web scraping API. Firecrawl handles all the complexity of scraping — it bypasses JavaScript rendering, removes ads and navigation clutter, and returns just the clean readable content of the blog post. This means it works on most modern blogs and content platforms.

### Step 2 — AI Summarization with GPT-4o
Once the raw blog content is retrieved, it's passed to an **Agno AI agent** powered by **OpenAI's GPT-4o** model. The agent is instructed to read the full blog and produce a concise, engaging summary that sounds natural when spoken aloud — not like a bullet-point list, but like something a podcast host would actually say. The summary is capped at 2000 characters to stay within voice generation limits and keep the episode tight.

### Step 3 — Voice Generation with ElevenLabs
The podcast script is then sent to **ElevenLabs**, one of the most realistic text-to-speech platforms available. The app uses the `eleven_multilingual_v2` model with a pre-selected voice (George, voice ID: `JBFqnCBsd6RMkjVDRZzb`). ElevenLabs streams back the audio in chunks, which the app assembles into a complete MP3 file.

### Step 4 — Playback and Download
The final audio is displayed directly in the Streamlit interface. You can listen to it right in the browser, or download it as an `.mp3` file to your device. You can also expand the "Podcast Summary" section to read the script that was generated.

---

## � Features

- 🔍 **Smart Blog Scraping** — Uses Firecrawl to extract clean content from any public blog URL, handling JavaScript-heavy sites automatically
- 🧠 **Conversational AI Summarization** — GPT-4o rewrites the blog as a natural, engaging podcast script rather than a dry summary
- 🎙️ **Realistic Voice Generation** — ElevenLabs produces high-quality, human-sounding audio from the script
- 🔐 **Runtime API Key Input** — All API keys are entered securely in the sidebar at runtime — nothing is hardcoded or stored
- 🎧 **In-Browser Audio Playback** — Listen to the generated podcast directly inside the app without downloading anything
- 📥 **One-Click MP3 Download** — Download the podcast as a standard `.mp3` file to your device
- 📄 **Script Viewer** — Expand the summary panel to read the full podcast script that was generated
- ⚡ **Instant Feedback** — A spinner shows progress while the app is working, and clear error messages appear if something goes wrong

---

## 🛠️ Tech Stack

| Tool | Role | Why It's Used |
|------|------|---------------|
| [Streamlit](https://streamlit.io) | Web UI framework | Simple Python-based UI, no frontend code needed |
| [Agno](https://github.com/agno-agi/agno) | AI agent framework | Manages the GPT-4o agent and tool integrations |
| [OpenAI GPT-4o](https://platform.openai.com) | Language model | Best-in-class summarization and conversational writing |
| [Firecrawl](https://firecrawl.dev) | Web scraping API | Reliable scraping of modern, JavaScript-rendered blogs |
| [ElevenLabs](https://elevenlabs.io) | Text-to-speech API | Produces the most natural-sounding AI voices available |

---

## 📋 Prerequisites

Before you can run this app, you need the following:

### Python
- Python **3.8 or higher** must be installed on your machine
- You can check your version by running `python --version` in your terminal

### API Keys
You will need active accounts and API keys from three services:

1. **OpenAI API Key**
   - Sign up at [platform.openai.com](https://platform.openai.com)
   - Go to API Keys section and create a new secret key
   - Make sure your account has access to GPT-4o (requires a paid plan)

2. **ElevenLabs API Key**
   - Sign up at [elevenlabs.io](https://elevenlabs.io)
   - Go to your Profile Settings to find your API key
   - The free tier includes a limited number of characters per month

3. **Firecrawl API Key**
   - Sign up at [firecrawl.dev](https://firecrawl.dev)
   - Your API key is available in the dashboard after signing in
   - Free tier available with usage limits

---

## ⚙️ Installation & Setup

Follow these steps carefully to get the app running on your local machine.

### 1. Clone the Repository

```bash
git clone https://github.com/Shubhamsaboo/awesome-llm-apps
cd ai_agent_tutorials/ai_blog_to_podcast_agent
```

### 2. Create a Virtual Environment (Recommended)

It's best practice to use a virtual environment to avoid dependency conflicts with other Python projects.

```bash
# Create the virtual environment
python -m venv venv

# Activate it — on Windows
venv\Scripts\activate

# Activate it — on macOS/Linux
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

This will install all required packages including Streamlit, Agno, OpenAI, Firecrawl, and ElevenLabs.

### 4. Run the App

```bash
streamlit run blog_to_podcast_agent.py
```

Streamlit will automatically open the app in your default browser at `http://localhost:8501`.

---

## 🧭 Using the App

Once the app is running, here's how to use it:

1. **Enter your API keys** in the left sidebar — OpenAI, ElevenLabs, and Firecrawl keys are all required. The Generate button stays disabled until all three are filled in.

2. **Paste a blog URL** into the main input field. This can be any publicly accessible blog post — Medium articles, personal blogs, tech blogs, news articles, etc.

3. **Click "🎙️ Generate Podcast"** — the app will show a spinner while it works through the scraping, summarization, and audio generation steps.

4. **Listen or Download** — once complete, an audio player appears in the app. Hit play to listen, or click the Download button to save the `.mp3` to your device.

5. **Read the script** — click the "📄 Podcast Summary" expander below the audio player to read the full text of the generated podcast episode.

---

## ☁️ Deployment

You can deploy this app to the cloud so anyone can use it from a browser — no local setup required.

### Option 1 — Streamlit Community Cloud (Recommended, Free)

Streamlit offers free hosting specifically for Streamlit apps. It's the easiest option and requires no configuration files.

1. Push your project to a **public GitHub repository**
2. Go to [share.streamlit.io](https://share.streamlit.io) and sign in with GitHub
3. Click **"New app"** and select your repository
4. Set the **main file path** to `blog_to_podcast_agent.py`
5. Click **Deploy**

Streamlit Cloud will automatically detect your `requirements.txt` and install all dependencies. Your app will be live at a public URL within a few minutes.

> Note: Since API keys are entered at runtime in the sidebar, you don't need to configure any environment variables for this app.

---

### Option 2 — Railway

Railway is a flexible cloud platform that works well for Python apps.

1. Sign up at [railway.app](https://railway.app)
2. Create a **New Project** and connect your GitHub repository
3. Add a `Procfile` in the root of your project with this content:
   ```
   web: streamlit run blog_to_podcast_agent.py --server.port=$PORT --server.address=0.0.0.0
   ```
4. Railway will detect the `requirements.txt` and deploy automatically

---

### Option 3 — Render

1. Sign up at [render.com](https://render.com)
2. Create a **New Web Service** and connect your GitHub repo
3. Set the **Build Command** to:
   ```
   pip install -r requirements.txt
   ```
4. Set the **Start Command** to:
   ```
   streamlit run blog_to_podcast_agent.py --server.port=$PORT --server.address=0.0.0.0
   ```
5. Deploy

---

## 📁 Project Structure

```
ai_blog_to_podcast_agent/
│
├── blog_to_podcast_agent.py   # Main application file — all logic lives here
├── requirements.txt           # All Python dependencies with minimum versions
├── .gitignore                 # Tells Git to ignore venv/, .env, __pycache__, etc.
└── README.md                  # This file
```

### What each file does

- **`blog_to_podcast_agent.py`** — The entire app in a single file. Sets up the Streamlit UI, handles API key input, creates the Agno agent with Firecrawl tools, runs the summarization, calls ElevenLabs for audio, and renders the result.

- **`requirements.txt`** — Lists all pip packages needed to run the app. Used by both local setup and cloud deployment platforms to install dependencies automatically.

- **`.gitignore`** — Prevents unnecessary or sensitive files from being committed to Git. Specifically excludes the `venv/` folder, `.env` files, and Python cache files.

---

## ⚠️ Important Notes

- **All three API keys are required** — the Generate button is intentionally disabled until OpenAI, ElevenLabs, and Firecrawl keys are all entered
- **Blog must be publicly accessible** — the app cannot scrape pages behind a login or paywall
- **Summary is capped at 2000 characters** — this keeps the podcast concise and within ElevenLabs' recommended input length
- **Voice is pre-configured** — the app uses ElevenLabs voice ID `JBFqnCBsd6RMkjVDRZzb` (George) with the `eleven_multilingual_v2` model. You can change this in the source code if you prefer a different voice
- **API costs apply** — each generation uses OpenAI tokens and ElevenLabs characters, both of which are billed based on usage beyond free tier limits

---

## 🐛 Troubleshooting

**"Error: ..." appears after clicking Generate**
- Double-check that all three API keys are correct and active
- Make sure the blog URL is publicly accessible and not behind a login
- Check that your OpenAI account has GPT-4o access (requires a paid plan)

**Audio doesn't play in the browser**
- Try downloading the MP3 and playing it locally
- Some browsers may have autoplay restrictions

**Firecrawl returns empty content**
- Some websites block scraping. Try a different blog URL
- Make sure the URL includes `https://`

**App won't start locally**
- Make sure your virtual environment is activated before running `streamlit run`
- Confirm all packages installed without errors by re-running `pip install -r requirements.txt`

---

## 📄 License

This project is part of the [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) repository by [@Shubhamsaboo](https://github.com/Shubhamsaboo).
