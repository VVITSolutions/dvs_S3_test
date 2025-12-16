```markdown
# DVC Test with S3 Remote

This repository demonstrates **Data Version Control (DVC)** setup with **Amazon S3** as remote storage.

- GitHub tracks code + small `.dvc` metadata files
- Large data files (e.g., CSVs) are stored in S3 bucket `dvc-test-ravi`
- Local workspace always restores files with **original filenames** (e.g., `department_data.csv`)

## Project Structure
```
.

├── .dvc/                              # DVC internal files (committed to Git)

├── .gitignore

├── data/
│   └── department_data.csv.dvc        # Small pointer file (tracks versions)

└── data/department_data.csv           # Actual data file (ignored by Git, managed by DVC)
```

## Initial DVC Setup (One-Time Only)

Run these commands in your project root after cloning or creating the repo.

1. **Install DVC with S3 support**
   ```bash
   pip install "dvc[s3]"
   ```

2. **Initialize DVC in the existing Git repository**
   ```bash
   dvc init
   git add .dvc
   git commit -m "Initialize DVC project"
   ```

3. **Configure AWS credentials for S3 access**
   ```bash
   aws configure
   ```
   (Provide your AWS Access Key ID, Secret Access Key, region, etc.)

4. **Add S3 bucket as DVC remote (default)**
   ```bash
   dvc remote add -d origin s3://dvc-test-ravi
   git add .dvc/config
   git commit -m "Configure S3 remote (dvc-test-ravi)"
   ```

5. **Track your first data file**
   ```bash
   dvc add data/department_data.csv
   git add data/department_data.csv.dvc
   git commit -m "Add department_data.csv to DVC tracking"
   ```

6. **Push data to S3 and code to GitHub**
   ```bash
   dvc push
   git push origin main
   ```

## How to Clone and Get Data (For Collaborators)

```bash
git clone https://github.com/VVITSolutions/dvs_S3_test.git
cd dvs_S3_test

pip install "dvc[s3]"
aws configure    # Set up AWS credentials

dvc pull         # Downloads latest data from S3 with original filename
```

## How to Update Data (Add New Version)

When you modify `data/department_data.csv`:

```bash
# 1. Update DVC tracking (detects changes and updates pointer)
dvc add data/department_data.csv

# 2. Commit the updated .dvc pointer file
git add data/department_data.csv.dvc
git commit -m "Update department_data.csv - new version (describe changes)"

# 3. Push new data version to S3
dvc push

# 4. Push code to GitHub
git push origin main
```

## Optional: Upload Timestamped Human-Readable Copy to S3

DVC stores files in S3 with hashed names (e.g., `03/035d8c8c...`) for efficiency and integrity.  
To also keep a timestamped, readable copy for easy browsing:

```bash
TIMESTAMP=$(date +"%Y%m%d_%H%M%S")
aws s3 cp data/department_data.csv s3://dvc-test-ravi/department_data_${TIMESTAMP}.csv
```

## Notes

- Files in S3 use **content-based hashed names** — this is standard DVC behavior for deduplication and integrity.
- `dvc pull` or `dvc checkout` always restores the **original filename** locally.
- Never commit large data files directly to Git — they are ignored via `.gitignore`.
- The `.dvc` files (pointers and config) **must** be committed to Git.

Happy data versioning! 🚀
```
