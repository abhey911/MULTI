# 🔬 Multi-Agent Research Assistant

A production-ready Streamlit web application that automates comprehensive research using 4 specialized AI agents powered by different LLM providers (Groq, OpenRouter, Google Gemini).

## ✨ Features

- **Multi-Agent System**: 4 specialized agents working in sequence
- **Multiple LLM Providers**: Groq, OpenRouter, and Google Gemini
- **Automated Web Research**: DuckDuckGo search with web scraping
- **Comprehensive Reports**: 2000-3000 word markdown reports
- **Real-time Progress**: Live updates as agents work
- **Report Management**: Save and download research reports
- **Free Tier Friendly**: Optimized for free API tiers

## 🤖 Agent Architecture

1. **Researcher Agent** (Groq - Llama 3.3 70B)
   - Searches web using DuckDuckGo
   - Scrapes and gathers content
   - Collects 10-15 credible sources

2. **Analyzer Agent** (Groq - Llama 3.3 70B)
   - Cross-references sources
   - Identifies patterns and trends
   - Extracts 5-10 key insights

3. **Writer Agent** (OpenRouter - Llama 3.1 8B)
   - Creates 2000-3000 word reports
   - Structures with intro, main sections, conclusion
   - Applies proper citations

4. **Critic Agent** (Google Gemini 2.0)
   - Reviews accuracy and completeness
   - Provides quality score (0-10)
   - Gives constructive feedback

## 📋 Prerequisites

- Python 3.9 or higher
- API keys from:
  - [Groq](https://console.groq.com/keys) - Free: 14,400 requests/day
  - [OpenRouter](https://openrouter.ai/keys) - Free tier available
  - [Google Gemini](https://aistudio.google.com/apikey) - Free: 1,500 requests/day

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd multi-agent-research
```

### 2. Create Virtual Environment

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**Mac/Linux:**
```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API Keys

```bash
# Copy the example file
copy .env.example .env

# Edit .env and add your API keys
```

Your `.env` file should look like:
```env
GROQ_API_KEY=gsk_your_key_here
GROQ_MODEL=llama-3.3-70b-versatile

OPENROUTER_API_KEY=sk-or-v1-your_key_here
OPENROUTER_MODEL=meta-llama/llama-3.1-8b-instruct:free

GOOGLE_API_KEY=AIzaSy_your_key_here
GEMINI_MODEL=gemini-2.0-flash

MAX_SEARCH_RESULTS=3
MAX_ITERATIONS=2
REQUEST_DELAY=2.0
RESEARCH_DEPTH=standard
```

### 5. Run the Application

```bash
streamlit run streamlit_app.py
```

The app will open in your browser at `http://localhost:8501`

## 🔑 Getting API Keys

### Groq (Researcher + Analyzer)
1. Visit https://console.groq.com/keys
2. Sign up with GitHub/Google
3. Click "Create API Key"
4. Copy key (starts with `gsk_`)
5. Add to `.env`: `GROQ_API_KEY=gsk_...`

### OpenRouter (Writer)
1. Visit https://openrouter.ai/keys
2. Sign up
3. Create API key (starts with `sk-or-v1-`)
4. Add to `.env`: `OPENROUTER_API_KEY=sk-or-v1-...`

### Google Gemini (Critic)
1. Visit https://aistudio.google.com/apikey
2. Create new project
3. Generate API key
4. Add to `.env`: `GOOGLE_API_KEY=AIzaSy...`

## 📖 Usage

1. **Enter Topic**: Type your research topic in the text box
   - Example: "Artificial Intelligence in Healthcare"

2. **Select Depth**: Choose research depth (quick/standard/deep)

3. **Start Research**: Click "Start Research" button

4. **Monitor Progress**: Watch real-time updates as agents work

5. **Review Report**: Read the generated markdown report

6. **Download**: Save the report to your local machine

## 📁 Project Structure

```
multi-agent-research/
├── streamlit_app.py              # Main Streamlit interface
├── requirements.txt               # All dependencies
├── .env                          # API keys (gitignored)
├── .env.example                  # API key template
├── README.md                     # This file
├── PROJECT_SPEC.md               # Detailed specifications
├── config/
│   └── agents_config.yaml        # Agent configurations
├── src/
│   ├── agents/                   # Agent implementations
│   │   ├── researcher.py
│   │   ├── analyzer.py
│   │   ├── writer.py
│   │   └── critic.py
│   ├── tasks/                    # Task definitions
│   │   └── research_tasks.py
│   ├── tools/                    # Research tools
│   │   ├── search_tool.py
│   │   ├── scraping_tool.py
│   │   └── processing_tool.py
│   └── utils/                    # Utilities
│       ├── config.py
│       ├── llm_factory.py
│       └── helpers.py
└── outputs/
    └── reports/                  # Generated reports
```

## ☁️ Deploy to Streamlit Cloud

### 1. Prepare Repository
```bash
git add .
git commit -m "Initial commit"
git push origin main
```

### 2. Deploy
1. Go to https://share.streamlit.io
2. Click "New app"
3. Connect your GitHub repository
4. Select main branch and `streamlit_app.py`

### 3. Configure Secrets
In App Settings → Secrets, add:
```toml
GROQ_API_KEY = "gsk_..."
OPENROUTER_API_KEY = "sk-or-v1-..."
GOOGLE_API_KEY = "AIzaSy..."
GROQ_MODEL = "llama-3.3-70b-versatile"
OPENROUTER_MODEL = "meta-llama/llama-3.1-8b-instruct:free"
GEMINI_MODEL = "gemini-2.0-flash"
MAX_SEARCH_RESULTS = "3"
MAX_ITERATIONS = "2"
REQUEST_DELAY = "2.0"
```

### 4. Deploy & Launch
Click "Deploy" and wait for deployment to complete!

## 🔧 Configuration

### Research Depth
- **Quick**: Fast research with minimal iterations
- **Standard**: Balanced speed and thoroughness (default)
- **Deep**: Comprehensive research with more iterations

### Environment Variables
Edit `.env` to customize:
- `MAX_SEARCH_RESULTS`: Results per search query (default: 3)
- `MAX_ITERATIONS`: Agent iteration limit (default: 2)
- `REQUEST_DELAY`: Delay between requests in seconds (default: 2.0)

## 🐛 Troubleshooting

### API Quota Exceeded
- **Groq**: 14,400 req/day across 2 agents
- **OpenRouter**: Check your free tier limits
- **Gemini**: 1,500 req/day for Critic only

**Solutions:**
1. Wait 24 hours for quota reset
2. Create new API key from different account
3. Reduce `MAX_ITERATIONS` in `.env`

### Import Errors
```bash
pip install --upgrade -r requirements.txt
```

### Module Not Found
Make sure you're in the project directory and virtual environment is activated.

### Streamlit Deployment Issues
- Ensure `requirements.txt` has all packages
- Check secrets are configured correctly
- Verify Python version compatibility (3.9+)

## 📊 Success Criteria

The system successfully:
- ✅ Accepts any research topic as input
- ✅ Searches web automatically with DuckDuckGo
- ✅ Generates 2000-3000 word reports
- ✅ Includes proper citations and references
- ✅ Displays real-time progress
- ✅ Saves reports with timestamps
- ✅ Handles API errors gracefully
- ✅ Works within free tier limits
- ✅ Deploys to Streamlit Cloud
- ✅ Provides professional output

## 🤝 Contributing

1. Fork the repository
2. Create feature branch: `git checkout -b feature-name`
3. Commit changes: `git commit -m "Add feature"`
4. Push to branch: `git push origin feature-name`
5. Submit pull request

## 📄 License

MIT License - Feel free to use and modify

## 🔗 Links

- **Documentation**: See [PROJECT_SPEC.md](PROJECT_SPEC.md) for detailed specs
- **Issues**: Report bugs on GitHub Issues
- **Repository**: https://github.com/abhey911/Multi_agent_research_assisttant

## 📞 Support

For questions or issues:
1. Check [PROJECT_SPEC.md](PROJECT_SPEC.md) for detailed information
2. Review troubleshooting section above
3. Open an issue on GitHub

---

**Built with ❤️ using CrewAI, Streamlit, and multiple LLM providers**
#   M U L T I  
 #   M U L T I  
 