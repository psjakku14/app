# GitHub Webhook Setup for Jenkins

## Automatic Trigger on Code Push

Follow these steps to enable Jenkins to automatically build when you push code:

### Step 1: Get Your Server IP
```bash
hostname -I
```

### Step 2: GitHub Webhook Configuration
1. Go to: https://github.com/psjakku14/app/settings/hooks
2. Click "Add webhook"
3. Enter Payload URL: `http://<your-server-ip>:8080/github-webhook/`
4. Content type: `application/json`
5. Select: "Just the push event"
6. Check: "Active"
7. Click "Add webhook"

### Step 3: Jenkins Pipeline Configuration
1. Go to Jenkins: http://localhost:8080
2. Click "New Item"
3. Job name: `python-app-cd-pipeline`
4. Select "Pipeline"
5. Click OK
6. Under "Build Triggers": Check "GitHub hook trigger for GITScm polling"
7. Under "Pipeline": Select "Pipeline script from SCM"
8. SCM: Git
9. Repository URL: `https://github.com/psjakku14/app.git` or `git@github.com:psjakku14/app.git`
10. Branch: `*/main`
11. Script Path: `Jenkinsfile`
12. Click Save

### Step 4: Test the Webhook
1. Make a code change and push:
   ```bash
   git add .
   git commit -m "Test webhook trigger"
   git push origin main
   ```
2. Jenkins should automatically build!

### Step 5: Check Build Status
1. Go to Jenkins: http://localhost:8080
2. Watch your job start building
3. Click the build number to see the pipeline progress
4. Check deployment to Kubernetes

## Troubleshooting

### Webhook not triggering?
1. Check webhook delivery at: https://github.com/psjakku14/app/settings/hooks
2. Click the webhook and check "Recent Deliveries"
3. Verify Jenkins plugins: Manage Jenkins > Plugins > GitHub Integration

### Build failing?
1. Check Jenkins logs: http://localhost:8080/log/all
2. Click the build number and check "Console Output"
3. Verify kubectl and docker are installed and working

