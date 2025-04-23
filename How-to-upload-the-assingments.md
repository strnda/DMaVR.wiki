
# 📁 How to Upload your Assingments to the GitHub Repository

---

## 🖥️ Option 1: Uploading Files via the GitHub Website

This method is great for small files or quick updates.

1. **Log in to GitHub**  
   Go to [https://github.com](https://github.com) and log in to your account.

2. **Navigate to your repository**  
   Use the search bar or go to your profile to find the repository you want to update.

3. **Click `Add file` > `Upload files`**  
   You'll see this button near the top right above the file list.

4. **Upload your files**  
   Drag and drop your files into the window, or click `choose your files` to browse from your computer.

5. **Add a commit message**  
   Scroll down and write a short message describing your upload (e.g., `"Add new images"`).

6. **Commit directly to the main branch**  
   Make sure the option “Commit directly to the `main` branch” is selected.

7. **Click `Commit changes`**  
   Your files will be uploaded and added to the repository.

---

## 💻 Option 2: Uploading Files via Git & Terminal

Use this method for larger projects or if you're working regularly with Git.

> **Note:** Git must be installed, and the repository must be cloned to your local machine.

### Step 1: Open your terminal (Command Prompt, Terminal, Git Bash, etc.)

### Step 2: Navigate to your repository folder
```bash
cd path/to/your/repo
```

### Step 3: Move or copy the files into this folder  
Place the files you want to upload into the local folder of your repository.

### Step 4: Check the file status
```bash
git status
```

### Step 5: Stage the files
```bash
git add .
```
Use `.` to add all changes, or specify individual files like `git add file.txt`

### Step 6: Commit the changes
```bash
git commit -m "Add new files"
```

### Step 7: Push the changes to GitHub
```bash
git push origin main
```
> Replace `main` with your branch name if you're not using the default branch.

---

## ✅ Success!
Your files are now uploaded to your GitHub repository.

---

### 💡 Tips:
- Use meaningful commit messages.
- Pull (`git pull origin main`) before pushing to avoid conflicts.
- Follow file naming convention: assingmentnumber_yourname.R (eg. 01_john_doe.R)
