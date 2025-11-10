# 🚀 Getting Started with Vibe Matcher

## ✅ Pre-Flight Checklist

Before running the notebook, complete these steps:

### Step 1: Verify Python Installation
```bash
python --version
```
**Required**: Python 3.9 or higher

### Step 2: Install Dependencies
```bash
cd vibematcher
pip install -r requirements.txt
```

### Step 3: Get OpenAI API Key
1. Visit: https://platform.openai.com/signup
2. Create account (free tier available)
3. Go to: https://platform.openai.com/api-keys
4. Click "Create new secret key"
5. Copy the key (starts with `sk-`)

### Step 4: Configure Environment
```bash
# Copy template
cp .env.example .env

# Edit .env file and add your key:
# OPENAI_API_KEY=sk-your-actual-key-here
```

### Step 5: Launch Jupyter
```bash
jupyter notebook vibe_matcher.ipynb
```
OR
```bash
jupyter lab
```

### Step 6: Run the Notebook
1. Click first cell
2. Press `Shift + Enter` to run each cell
3. Or use "Cell → Run All"

---

## 📋 Quick Verification

After setup, verify everything works:

### Test 1: Check API Key
In a Python shell or notebook cell:
```python
import os
from dotenv import load_dotenv
load_dotenv()
print(os.getenv('OPENAI_API_KEY')[:10])  # Should print first 10 chars
```

### Test 2: Test OpenAI Connection
```python
from openai import OpenAI
client = OpenAI(api_key=os.getenv('OPENAI_API_KEY'))
response = client.embeddings.create(
    input="test",
    model="text-embedding-ada-002"
)
print(f"✅ Connected! Embedding dim: {len(response.data[0].embedding)}")
```

### Test 3: Run First Query
After running all notebook cells, try a custom query:
```python
my_query = "casual weekend brunch outfit"
matches, latency, _ = find_top_matches(my_query, df_products, top_k=3)
display_matches(my_query, matches, latency)
```

---

## 🎯 What to Expect

### Runtime
- **First run**: ~2-3 minutes (embedding generation)
- **Subsequent runs**: Same (embeddings regenerated each time)
- **Per query**: ~0.5-1.0 seconds

### Output
You should see:
1. ✅ Dependencies loaded
2. 📦 10 products created
3. 🔄 Embedding generation progress
4. 🔍 3 test query results with scores
5. 📊 Performance metrics
6. 📈 Two visualization plots
7. 🔬 Edge case test results

### Expected Scores
- **Good matches**: 0.75-0.90
- **Moderate matches**: 0.55-0.75
- **Weak matches**: <0.55

---

## 🔧 Troubleshooting

### Issue: "No module named 'openai'"
**Fix**: 
```bash
pip install -r requirements.txt --upgrade
```

### Issue: "API key not found"
**Fix**:
1. Verify `.env` file exists in project root
2. Check format: `OPENAI_API_KEY=sk-...` (no quotes, no spaces)
3. Restart Jupyter kernel: Kernel → Restart

### Issue: "Rate limit exceeded"
**Fix**:
- Wait 60 seconds and retry
- Free tier has limits (60 requests/min)
- Code includes 0.1s delays between calls

### Issue: "Invalid API key"
**Fix**:
1. Regenerate at https://platform.openai.com/api-keys
2. Update `.env` file
3. Restart kernel

### Issue: Jupyter won't start
**Fix**:
```bash
pip install jupyter notebook --upgrade
jupyter notebook --version  # Verify installation
```

---

## 💡 Tips for Success

1. **Run cells in order**: Don't skip cells, they depend on each other
2. **Wait for completion**: Let each cell finish before running the next
3. **Check outputs**: Verify each step produces expected output
4. **Save API key securely**: Never commit `.env` to Git
5. **Monitor costs**: Check usage at https://platform.openai.com/usage

---

## 📚 Documentation Guide

- **New to project?** → Start with `README.md`
- **Installing?** → Follow `SETUP_GUIDE.md`
- **Quick lookup?** → Use `QUICK_REFERENCE.md`
- **Understanding deliverables?** → Read `PROJECT_SUMMARY.md`
- **Running now?** → You're in the right place! ✅

---

## 🎓 Learning Path

### Beginner
1. Run notebook as-is
2. Observe outputs and scores
3. Try custom queries in cell 11

### Intermediate
1. Add 2-3 more products to dataset
2. Adjust similarity threshold
3. Test with different query styles

### Advanced
1. Implement metadata filtering (price range)
2. Add weighted scoring (price + similarity)
3. Integrate with Pinecone for vector storage
4. Build simple web UI with Streamlit

---

## ✨ First Run Checklist

- [ ] Python 3.9+ installed
- [ ] Dependencies installed (`pip install -r requirements.txt`)
- [ ] OpenAI API key obtained
- [ ] `.env` file created with API key
- [ ] Jupyter launched
- [ ] Notebook opened (`vibe_matcher.ipynb`)
- [ ] All cells run successfully
- [ ] Visualizations displayed
- [ ] No error messages

---

## 🎉 Success!

If you see:
- ✅ All cells executed without errors
- 📊 Metrics showing good matches (>0.7)
- 📈 Two plots displayed
- 🔬 Edge cases handled

**Congratulations!** Your Vibe Matcher is working perfectly.

### Next Steps:
1. Experiment with custom queries
2. Review the reflection section
3. Consider implementing suggested improvements
4. Share your results!

---

## 📞 Need Help?

1. **Check troubleshooting** section above
2. **Review SETUP_GUIDE.md** for detailed instructions
3. **Verify API key** at OpenAI dashboard
4. **Restart Jupyter kernel** if things seem stuck
5. **Check Python version** (must be 3.9+)

---

**Happy Matching! 🎨✨**

*Estimated time to first successful run: 10-15 minutes*
