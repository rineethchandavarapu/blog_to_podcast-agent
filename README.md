# 📰 ➡️ 🎙️ Blog to Podcast Agent

A Streamlit app that converts any blog post into a podcast episode using AI. Paste a URL, get audio.

## How it works

1. Firecrawl scrapes the blog content
2. GPT-4o summarizes it into a conversational script (max 2000 chars)
3. ElevenLabs converts the script to audio

## Requirements

- Python 3.8+
- API keys for [OpenAI](https://platform.openai.com), [ElevenLabs](https://elevenlabs.io), and [Firecrawl](https://firecrawl.dev)

## Setup

```bash
git clone https://github.com/Shubhamsaboo/awesome-llm-apps
cd ai_agent_tutorials/ai_blog_to_podcast_agent
pip install -r requirements.txt
streamlit run blog_to_podcast_agent.py
```

Enter your API keys in the sidebar, paste a blog URL, and click "Generate Podcast".

## Output

- Playable audio in the browser
- Downloadable `.mp3` file
- Expandable text summary
