# Deployment Guide

## How to use the framework

### 1. Start with Ground Zero
Never begin with the query alone if the task is non-trivial. Fill the required direction fields first.

### 2. Match capability to task type
- interpretive work -> qualitative or mixed
- measurement/modeling -> quantitative or mixed
- incomplete evidence -> abductive mode

### 3. Keep context selective
Only include what changes the answer.

### 4. Tighten constraints for important outputs
The higher the stakes, the stricter the evidentiary and verification requirements should be.

### 5. Add humans at the right points
Human review is most valuable for domain validity, ethics, and ambiguous interpretation.

## Recommended workflow

1. Fill Ground Zero
2. Add context
3. Configure capability
4. Set constraints
5. Run task
6. Perform verification
7. Human review where required
8. Deliver output

## GitHub upload options

### Option A: Web upload
1. Create a new repository on GitHub
2. Click **Add file** -> **Upload files**
3. Drag the contents of this project folder into GitHub
4. Commit changes

### Option B: Git CLI
```bash
git init
git add .
git commit -m "Initial commit: 4C+V prompting framework"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/prompting-4cv-framework.git
git push -u origin main
```

## Recommended repository metadata
- Repository name: `prompting-4cv-framework`
- Description: `A first-principles prompting framework for reliable work with frontier AI models`
- Topics: `prompting`, `llm`, `ai`, `prompt-engineering`, `verification`, `framework`
