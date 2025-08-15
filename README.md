## Host a Static Website with GitHub Pages
This is a simple HTML website hosted for **free** using **GitHub Pages**.

## 📌 Project Overview
The purpose of this project is to demonstrate how to deploy a static HTML/CSS website using GitHub Pages.

## 🚀 Live Demo
Once configured, your live site will be available at:
```
https://<your-username>.github.io/<your-repo-name>/
```
*(Replace `<your-username>` and `<your-repo-name>` with your details)*

## 📂 Folder Structure
```
my-static-website/
│
├── index.html # Main HTML file
├── style.css # Custom styles (optional)
└── README.md # Project documentation
```
## 🛠 Steps to Deploy Using GitHub Pages

### 1. Create Repository
1. Go to [GitHub](https://github.com) and log in.
2. Click **+** → **New repository**.
3. Name it (e.g., `my-static-website`), select **Public**, and click **Create repository**.

### 2. Add Website Files
- Create an `index.html` file on your computer:
```
<!DOCTYPE html>
<html>
  <head>
    <title>My Static Website</title>
  </head>
  <body>
    <h1>Welcome to My Static Website!</h1>
    <p>Deployed using GitHub Pages.</p>
  </body>
</html>
```
### 3. Push Files to GitHub

**Option A:** Upload via GitHub Website
- Go to your repository.
- Click Add file → Upload files.
- Select your files and Commit changes.

**Option B:** Using Git

```
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
# Copy your index.html and style.css here
git add .
git commit -m "Add website files"
git push origin main
```

### 4. Enable GitHub Pages
1.Go to your repository Settings.

2.Select the Pages tab.

3.Under Source, set:

* Branch: main

* Folder: / (root)

4.Save changes.

### 5. Access Your Site
* Wait a few minutes, then visit the link shown in the Pages settings

## 🎨 Customization

* Edit index.html and style.css to personalize your site.

* Changes pushed to GitHub will update your site automatically.

## ✅ Outcome

You now have a live static website hosted for free using GitHub Pages.