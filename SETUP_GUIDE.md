# 🚀 Vibe Matcher Setup Guide

## Prerequisites

- Python 3.9 or higher
- pip package manager
- OpenAI API account (free tier works)

## Step-by-Step Setup

### 1. Install Dependencies

Open your terminal in the `vibematcher` directory and run:

```bash
pip install -r requirements.txt
```

This installs:
- `openai` - OpenAI API client
- `pandas` - Data manipulation
- `scikit-learn` - Cosine similarity
- `matplotlib` - Visualizations
- `numpy` - Numerical operations
- `python-dotenv` - Environment variables
- `jupyter` - Notebook environment

### 2. Get OpenAI API Key

1. Go to https://platform.openai.com/signup
2. Create an account (free tier available)
3. Navigate to https://platform.openai.com/api-keys
4. Click "Create new secret key"
5. Copy the key (starts with `sk-`)

**Important**: Keep your API key secret! Never commit it to Git.

### 3. Configure Environment

Create a `.env` file in the project root:

```bash
# On Windows (PowerShell)
Copy-Item .env.example .env

# On Mac/Linux
cp .env.example .env
```

Edit `.env` and replace `your-api-key-here` with your actual key:

```
OPENAI_API_KEY=sk-proj-abc123...
```

### 4. Launch Jupyter Notebook

**Option A: Classic Notebook**
```bash
jupyter notebook
```

**Option B: JupyterLab (recommended)**
```bash
jupyter lab
```

Your browser will open automatically. Navigate to `vibe_matcher.ipynb`.

### 5. Run the Notebook

1. Click on the first cell
2. Press `Shift + Enter` to run each cell sequentially
3. Or use "Run All" from the Cell menu

**Expected Runtime**: 2-3 minutes for all cells (depends on API latency)

## 🔧 Troubleshooting

### Issue: "ModuleNotFoundError"

**Solution**: Ensure you're in the correct environment and dependencies are installed:
```bash
pip install -r requirements.txt --upgrade
```

### Issue: "OpenAI API Key not found"

**Solution**: 
1. Verify `.env` file exists in the project root
2. Check the key format: `OPENAI_API_KEY=sk-...`
3. Restart Jupyter kernel: Kernel → Restart

### Issue: "Rate limit exceeded"

**Solution**: 
- Free tier has rate limits
- Add `time.sleep(0.2)` between API calls (already included)
- Wait a few minutes and retry

### Issue: "Invalid API key"

**Solution**:
1. Regenerate key at https://platform.openai.com/api-keys
2. Update `.env` file
3. Restart Jupyter kernel

## 🌐 Using Google Colab (Alternative)

If you prefer cloud-based execution:

1. Go to https://colab.research.google.com/
2. Upload `vibe_matcher.ipynb`
3. Add API key to Colab Secrets:
   - Click 🔑 icon in left sidebar
   - Add secret: Name = `OPENAI_API_KEY`, Value = your key
4. Uncomment the Colab-specific lines in cell 2:
   ```python
   from google.colab import userdata
   os.environ['OPENAI_API_KEY'] = userdata.get('OPENAI_API_KEY')
   ```
5. Run all cells

## 📊 Expected Output

When running successfully, you'll see:

1. **Setup**: ✅ Dependencies loaded
2. **Data**: 📦 Created 10 products
3. **Embeddings**: ✅ Generated embeddings (dim: 1536)
4. **Queries**: 3 test queries with top-3 matches each
5. **Metrics**: Average latency, similarity scores, quality distribution
6. **Visualizations**: 2 plots (latency & score distribution)
7. **Edge Cases**: 3 edge case tests with fallback handling

## 💰 Cost Estimate

**OpenAI API Costs** (text-embedding-ada-002):
- $0.0001 per 1K tokens
- This notebook: ~13 embedding calls × ~50 tokens = ~650 tokens
- **Total cost**: < $0.01 per full run

Free tier includes $5 credit, enough for 500+ runs.

## 🎯 Next Steps

After successful setup:

1. **Experiment**: Try your own vibe queries in cell 5
2. **Customize**: Add more products to the dataset
3. **Analyze**: Review similarity scores and patterns
4. **Extend**: Implement suggested improvements from reflection section

## 📚 Additional Resources

- [OpenAI Embeddings Guide](https://platform.openai.com/docs/guides/embeddings)
- [Jupyter Notebook Docs](https://jupyter-notebook.readthedocs.io/)
- [Cosine Similarity Explained](https://en.wikipedia.org/wiki/Cosine_similarity)

## 🆘 Still Having Issues?

Check:
1. Python version: `python --version` (should be 3.9+)
2. Pip version: `pip --version`
3. Jupyter installation: `jupyter --version`
4. API key validity at OpenAI dashboard

---

**Happy Matching! 🎨✨**
