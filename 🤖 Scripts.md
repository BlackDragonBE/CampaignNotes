---
obsidianUIMode: preview
---

```powershell
# 
# Pull
#
cd @vault_path
git pull
```

```powershell
# 
# Commit all
#
cd @vault_path
git pull
git add . ; git commit -m "Update vault" ; git push
```

```powershell
#
# Rebuild and publish website
#
cd @vault_path
cd ..\CampaignNotesWebsite
git pull
npm run build
git add . ; git commit -m "Update content" ; git push
```