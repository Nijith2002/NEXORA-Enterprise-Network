# GitHub Upload Guide

## Prepare the folder
Place the final Packet Tracer file in the root as `NEXORA_ENTERPRISE_NETWORK_FINAL.pkt`. Keep the README, `docs/` and `images/` folders alongside it.

## Create the GitHub repository
1. Sign in to GitHub and select **New repository**.
2. Name it `NEXORA-Enterprise-Network`.
3. Add description: `Multi-site enterprise network simulation using Cisco Packet Tracer`.
4. Choose Public or Private according to the assignment requirements.
5. Create the repository.

## Upload with GitHub Desktop
1. Open GitHub Desktop.
2. Choose **File → Add Local Repository** and select the project folder.
3. If it is not yet a Git repository, choose to create one in that folder.
4. Review the changed files.
5. Commit with message: `Add NEXORA enterprise network project and documentation`.
6. Select **Publish repository**.

## Upload with Git commands
Run from inside the project folder, replacing the username and URL:
```bash
git init
git add .
git commit -m "Add NEXORA enterprise network project and documentation"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/NEXORA-Enterprise-Network.git
git push -u origin main
```

## Before publishing
- Include the final `.pkt` file.
- Add readable topology and test screenshots.
- Open the uploaded `.pkt` file to ensure it is not corrupted.
- Do not upload passwords, private credentials or unrelated personal files.
- If the `.pkt` file exceeds GitHub's normal file-size limit, use Git LFS or an approved alternative.
- Keep known issues and pending tests clearly documented.
