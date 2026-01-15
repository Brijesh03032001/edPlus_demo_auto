# Auto Deploy Service 🚀

**Automatically deploy ANY GitHub repository to AWS with intelligent build detection!**

## 🎯 What It Does

This service can deploy any static website or frontend project from GitHub to AWS:
- ✅ **Detects** if it's a static HTML site or needs npm build
- ✅ **Builds** the project automatically if needed
- ✅ **Deploys** to S3 + CloudFront CDN
- ✅ **Returns** live website URL

---

## 📁 Project Structure

```
auto-deploy-service/
├── .github/
│   └── workflows/
│       └── auto-deploy.yml    # Smart deployment workflow
├── terraform/
│   ├── provider.tf
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
└── README.md
```

---

## 🚀 How to Use

### **Prerequisites**
1. AWS credentials configured in GitHub Secrets:
   - `AWS_ACCESS_KEY_ID`
   - `AWS_SECRET_ACCESS_KEY`

### **Deploy Any Repository**

1. **Go to Actions tab** in your GitHub repo
2. **Click "Auto Deploy Any Repository"**
3. **Click "Run workflow"**
4. **Fill in the inputs:**
   - **Repository URL**: `https://github.com/username/repo-name`
   - **Repository Owner**: `username`
   - **Bucket Name**: `my-unique-bucket-name-2026` (lowercase, no underscores)
5. **Click "Run workflow"** button
6. **Watch it deploy!** 🎉

---

## 🧠 Smart Detection

The workflow automatically detects the project type:

### **Static HTML Project**
```
repo/
├── index.html
├── style.css
└── script.js
```
➡️ **Detected:** Static site  
➡️ **Action:** Deploy directly (no build)

### **NPM/React/Vue/Next.js Project**
```
repo/
├── package.json
├── src/
└── public/
```
➡️ **Detected:** NPM project  
➡️ **Action:** Run `npm install` → `npm run build` → Deploy

### **Build Output Detection**
Automatically finds the build directory:
- ✅ `dist/` (Vite, Vue)
- ✅ `build/` (Create React App)
- ✅ `out/` (Next.js)
- ✅ `public/` (fallback)

---

## 📋 Example Usage

### Example 1: Static HTML Site
```
Repository URL: https://github.com/johndoe/portfolio
Owner: johndoe
Bucket Name: johndoe-portfolio-2026
```

### Example 2: React App
```
Repository URL: https://github.com/janedoe/react-dashboard
Owner: janedoe
Bucket Name: janedoe-dashboard-2026
```

### Example 3: Vue.js Project
```
Repository URL: https://github.com/acmecorp/vue-app
Owner: acmecorp
Bucket Name: acmecorp-vue-app-2026
```

---

## 🎯 What Happens During Deployment

```
1. 📥 Clone the GitHub repository
2. 🔍 Detect project type (static HTML vs npm)
3. 📦 Install dependencies (if npm project)
4. 🔨 Build project (if build script exists)
5. 🏗️  Create S3 bucket via Terraform
6. ☁️  Create CloudFront distribution
7. 📤 Upload files to S3 with smart caching
8. 🔄 Invalidate CloudFront cache
9. ✅ Return live website URL
```

---

## ⚙️ Advanced Configuration

### Custom Build Commands

If the repo has a custom build command, the workflow will use `package.json`:

```json
{
  "scripts": {
    "build": "vite build"
  }
}
```

### Supported Project Types
- ✅ Static HTML/CSS/JS
- ✅ React (CRA, Vite)
- ✅ Vue.js
- ✅ Angular
- ✅ Next.js (static export)
- ✅ Svelte
- ✅ Any npm-based static site generator

---

## 📊 Deployment Output

After successful deployment, you'll get:

```
✅ Deployment Successful!

Repository: https://github.com/username/repo
Build Type: npm
S3 Bucket: my-bucket-2026
CloudFront ID: E1234567890ABC

🌐 Live Website:
https://d111111abcdef8.cloudfront.net
```

---

## 🔒 Security Notes

- GitHub repo must be **public** or you need to provide authentication
- AWS credentials are stored securely in GitHub Secrets
- S3 buckets are configured for public read access (website hosting)
- CloudFront enforces HTTPS

---

## 💰 Cost Estimate

**Per deployment:**
- S3: ~$0.50/month (1GB storage)
- CloudFront: Free tier → $0-5/month
- **Total: < $5/month per site**

---

## 🧹 Cleanup

To remove deployed resources:

```bash
cd auto-deploy-service/terraform
terraform destroy
```

---

## 🐛 Troubleshooting

**Error: "Bucket name already exists"**
- Bucket names are globally unique
- Try a different bucket name

**Error: "No build output found"**
- Check if `npm run build` creates a `dist/`, `build/`, or `out/` folder
- Verify package.json has a build script

**Error: "AWS credentials not found"**
- Add `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` to GitHub Secrets

---

## 🎓 Learn More

This is a **production-grade** CI/CD pipeline that demonstrates:
- GitHub Actions workflow_dispatch (manual triggers)
- Smart build detection
- Terraform infrastructure as code
- AWS S3 + CloudFront deployment
- Cache optimization strategies

---

**Built with ❤️ for effortless deployments!**
