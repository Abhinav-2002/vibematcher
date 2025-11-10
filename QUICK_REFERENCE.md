# 📋 Vibe Matcher Quick Reference

## 🎯 Project Components

### Notebook Sections
1. **Setup** - Dependencies & API configuration
2. **Data Prep** - 10 mock fashion products
3. **Embeddings** - OpenAI text-embedding-ada-002
4. **Vector Search** - Cosine similarity matching
5. **Testing** - 3 test queries + metrics
6. **Visualization** - Latency & score plots
7. **Edge Cases** - Fallback handling
8. **Reflection** - Findings & improvements

### Key Functions

```python
# Generate embedding for text
generate_embedding(text: str) -> List[float]

# Find top-k matches for query
find_top_matches(query: str, df: DataFrame, top_k: int, threshold: float)
# Returns: (matches_df, latency, similarity_scores)

# Display results
display_matches(query: str, matches: DataFrame, latency: float)
```

## 📊 Dataset Schema

```python
{
    "id": str,           # Product ID (P001-P010)
    "name": str,         # Product name
    "description": str,  # Rich description
    "vibes": List[str],  # Vibe tags
    "price": float,      # Price in USD
    "embedding": List[float]  # 1536-dim vector
}
```

## 🔍 Test Queries

### Main Tests
1. `"energetic urban chic"` → Urban Leather Jacket, Athletic Jogger Set
2. `"cozy comfortable weekend wear"` → Cashmere Sweater, Knit Cardigan
3. `"elegant sophisticated formal attire"` → Silk Midi Skirt, Minimalist Blazer

### Edge Cases
1. `"futuristic cyberpunk neon"` → No strong matches (fallback)
2. `"comfortable"` → Generic query (multiple matches)
3. `"luxury expensive designer premium"` → Redundant terms

## 📈 Metrics Thresholds

| Score Range | Quality | Interpretation |
|-------------|---------|----------------|
| > 0.7 | Good | Strong semantic match |
| 0.5 - 0.7 | Moderate | Partial match |
| < 0.5 | Low | Weak relevance |

## ⚡ Performance Benchmarks

- **Embedding Generation**: ~0.5-1.0s per call
- **Similarity Computation**: <0.01s (in-memory)
- **Total Query Latency**: ~0.5-1.0s
- **Embedding Dimension**: 1536
- **Cost per Run**: <$0.01

## 🛠️ Common Customizations

### Add More Products
```python
products_data.append({
    "id": "P011",
    "name": "Your Product",
    "description": "Detailed description...",
    "vibes": ["tag1", "tag2"],
    "price": 99.99
})
```

### Adjust Matching Threshold
```python
# Stricter matching (fewer results)
matches = find_top_matches(query, df, top_k=3, threshold=0.7)

# More lenient (more results)
matches = find_top_matches(query, df, top_k=5, threshold=0.3)
```

### Custom Query
```python
my_query = "vintage retro 90s streetwear"
matches, latency, scores = find_top_matches(my_query, df_products)
display_matches(my_query, matches, latency)
```

## 🔧 Troubleshooting Commands

```bash
# Check Python version
python --version

# Reinstall dependencies
pip install -r requirements.txt --upgrade

# Launch Jupyter
jupyter notebook

# Check API key (in Python)
import os
print(os.getenv('OPENAI_API_KEY')[:10])  # First 10 chars
```

## 📦 File Structure

```
vibematcher/
├── vibe_matcher.ipynb      # Main notebook ⭐
├── requirements.txt        # Dependencies
├── .env.example           # API key template
├── .env                   # Your API key (create this)
├── .gitignore            # Git exclusions
├── README.md             # Project overview
├── SETUP_GUIDE.md        # Detailed setup
└── QUICK_REFERENCE.md    # This file
```

## 🎨 Vibe Tags Reference

| Tag | Products | Style |
|-----|----------|-------|
| `boho` | Maxi Dress, Knit Cardigan | Bohemian, festival |
| `urban` | Leather Jacket, Jogger Set, Cargo Pants | City, streetwear |
| `cozy` | Cashmere Sweater, Knit Cardigan | Comfort, relaxed |
| `elegant` | Silk Skirt | Formal, sophisticated |
| `vintage` | Denim Jacket, Lace Blouse | Retro, classic |
| `athletic` | Jogger Set | Sporty, active |
| `romantic` | Lace Blouse | Feminine, delicate |
| `minimalist` | Blazer | Clean, professional |

## 🚀 Quick Start Commands

```bash
# 1. Install
pip install -r requirements.txt

# 2. Configure
cp .env.example .env
# Edit .env with your API key

# 3. Run
jupyter notebook vibe_matcher.ipynb
```

## 💡 Pro Tips

1. **Cache Embeddings**: Product embeddings are generated once, stored in DataFrame
2. **Rate Limiting**: Built-in 0.1s delay between API calls
3. **Fallback Logic**: If no matches above threshold, shows best available
4. **Batch Processing**: Can extend to batch multiple queries
5. **Cost Control**: Free tier $5 credit = 500+ full runs

## 🔗 Useful Links

- **OpenAI Dashboard**: https://platform.openai.com/
- **API Docs**: https://platform.openai.com/docs/guides/embeddings
- **Colab**: https://colab.research.google.com/

## 📞 Support

For issues:
1. Check SETUP_GUIDE.md troubleshooting section
2. Verify API key at OpenAI dashboard
3. Ensure Python 3.9+ and all dependencies installed
4. Restart Jupyter kernel if needed

---

**Last Updated**: Nov 2025 | **Version**: 1.0
