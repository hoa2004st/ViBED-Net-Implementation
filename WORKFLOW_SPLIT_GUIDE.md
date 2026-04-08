# ViBED-Net Workflow Split

## Two-Part Workflow: Local + Kaggle

### Part 1: Local Machine (CPU-intensive preprocessing)
**File**: `vibed-net-part1-local-preprocessing.ipynb`
- ✅ Run on your local machine
- Sections 1-5: Preprocessing & Augmentation
- Time: 30-60 minutes (much faster on local SSD)
- Creates ZIP file for upload

### Part 2: Kaggle (GPU-intensive training)  
**File**: `vibed-net-part2-kaggle-gpu.ipynb`
- ✅ Run on Kaggle with GPU
- Sections 6-14: Feature extraction & Training
- Time: 2-3 hours with GPU
- Uses the preprocessed data from Part 1

## Why Split?

### Problem
Kaggle's disk I/O is VERY slow for video augmentation:
- **Your experience**: 3 hours for 20 videos
- **At that rate**: 47+ hours total for Section 5 alone!

### Solution
- **Local machine**: Has fast SSD → Video augmentation is 10-50x faster
- **Kaggle GPU**: Excellent for deep learning → Feature extraction & training

## Workflow Steps

### Step 1: Run Part 1 Locally
```bash
# 1. Download Part 1 notebook
# 2. Update paths to your DAiSEE dataset location
# 3. Run all cells
# 4. Wait ~30-60 minutes
# 5. Get ZIP file: daisee-preprocessed-augmented.zip
```

### Step 2: Upload to Kaggle
```
1. Go to kaggle.com/datasets
2. Click "New Dataset"
3. Upload the ZIP file (may take 30-60 minutes depending on size)
4. Name it: "daisee-preprocessed-augmented"
5. Make it public or private (your choice)
```

### Step 3: Run Part 2 on Kaggle
```
1. Upload Part 2 notebook to Kaggle
2. Add your uploaded dataset as input
3. Enable GPU (T4 or P100)
4. Run all cells
5. Download results when complete
```

## Expected Timeline

| Task | Where | Time |
|------|-------|------|
| Part 1: Preprocessing | Local | 30-60 min |
| Upload ZIP to Kaggle | Browser | 30-60 min |
| Part 2: GPU training | Kaggle | 2-3 hours |
| **Total** | | **3-5 hours** |

vs. Running everything on Kaggle: **50+ hours** 😱

## Files Created

1. **vibed-net-part1-local-preprocessing.ipynb** ← Run this first on local machine
2. **vibed-net-part2-kaggle-gpu.ipynb** ← Creating now, run on Kaggle
3. **daisee-preprocessed-augmented.zip** ← Upload this to Kaggle datasets

## Alternative: Skip Augmentation

If you don't want to run Part 1 locally, you can also:
1. Set `SKIP_AUGMENTATION = True` in the config
2. Run the complete notebook on Kaggle
3. Accept lower accuracy but 10x faster execution
