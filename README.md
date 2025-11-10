# 🎨 Vibe Matcher: AI-Powered Fashion Recommendation System

A mini recommendation system that uses semantic embeddings to match fashion products with natural language "vibe queries" through cosine similarity.

## 🌟 Features

- **Semantic Search**: Natural language queries like "energetic urban chic" or "cozy weekend wear"
- **Vector Similarity**: OpenAI embeddings + cosine similarity for intelligent matching
- **Performance Metrics**: Latency tracking, similarity scoring, quality evaluation
- **Edge Case Handling**: Fallback mechanisms for low-confidence matches
- **Visualization**: Latency analysis and score distribution plots

## 📋 Requirements

- Python 3.9+
- OpenAI API key (free tier works)
- Dependencies listed in `requirements.txt`

## 🚀 Quick Start

### 1. Clone & Setup

```bash
cd vibematcher
pip install -r requirements.txt
```

### 2. Configure API Key

Create a `.env` file:

```bash
cp .env.example .env
```

Edit `.env` and add your OpenAI API key:

```
OPENAI_API_KEY=sk-your-actual-key-here
```

Get your key from: https://platform.openai.com/api-keys

### 3. Run the Notebook

**Option A: Jupyter Notebook**
```bash
jupyter notebook vibe_matcher.ipynb
```

**Option B: JupyterLab**
```bash
jupyter lab vibe_matcher.ipynb
```

**Option C: Google Colab**
1. Upload `vibe_matcher.ipynb` to Google Colab
2. Add your API key to Colab Secrets (key name: `OPENAI_API_KEY`)
3. Run all cells

## 📊 Dataset

10 mock fashion products with:
- Product name & ID
- Rich descriptions (style, materials, use cases)
- Vibe tags (boho, urban, cozy, etc.)
- Pricing

## 🧪 Test Queries

The notebook includes 3 main test queries:
1. "energetic urban chic"
2. "cozy comfortable weekend wear"
3. "elegant sophisticated formal attire"

Plus 3 edge case queries to test robustness.

## 📈 Evaluation Metrics

- **Latency**: Query processing time (avg, min, max)
- **Similarity Scores**: Cosine similarity (0-1 scale)
- **Quality Tiers**: 
  - Good: >0.7
  - Moderate: 0.5-0.7
  - Low: <0.5

## 🔮 Future Improvements

1. **Vector Database**: Integrate Pinecone/Weaviate for production scale
2. **Hybrid Search**: Combine semantic + keyword + filters
3. **Fine-tuning**: Train fashion-specific embedding model
4. **User Feedback**: CTR tracking and personalization
5. **Multi-modal**: Add image embeddings (CLIP)

## 📝 Project Structure

```
vibematcher/
├── vibe_matcher.ipynb    # Main notebook
├── requirements.txt      # Python dependencies
├── .env.example         # API key template
└── README.md           # This file
```

## 💡 Why AI at Nexora?

AI transforms product discovery by understanding emotional and aesthetic intent beyond keywords. This prototype demonstrates how semantic embeddings capture nuanced style preferences, enabling personalized recommendations that drive engagement and conversion.

## 🛠️ Tech Stack

- **Embeddings**: OpenAI text-embedding-ada-002
- **Vector Math**: NumPy, scikit-learn
- **Data**: Pandas
- **Visualization**: Matplotlib
- **Environment**: Jupyter Notebook

## 📄 License

MIT License - Feel free to use for learning and prototyping!

## 🤝 Contributing

This is a prototype/demo project. For production use, consider the improvements outlined in the reflection section.

---

**Built with ❤️ for intelligent fashion discovery**
