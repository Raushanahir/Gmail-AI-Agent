# Project Assets & Demo Video Guide

This folder stores visual architecture assets and optional demo recordings for the **Gmail AI Agent** repository.

## Included Files

- `how-it-works.png` — High-level 5-step workflow architecture diagram (`Schedule Trigger` -> `Gmail – Fetch Emails` -> `AI Agent + Google Gemini` -> `Airtable` -> `Mark as Read`, plus `Optional: Send Email`).
- `workflow-architecture.png` — Screenshot of the live n8n workflow canvas showing the trigger, Gmail nodes, AI Agent + Google Gemini Chat Model, Airtable record creation, and mark-as-read step.

## Demo Videos

The project walkthrough videos are hosted on Google Drive and linked from `README.md`:

- [Workflow Demo Video (Google Drive)](https://drive.google.com/file/d/1Q6h1CvOVZPxdHGx1AMFrkyfRPBGdyMPJ/view?usp=sharing) — Live n8n workflow execution.
- [How It Works Explanation Video (Google Drive)](https://drive.google.com/file/d/1U461Bzvy1IkthJQsZb6RQHmETBIEI6Nd/view?usp=sharing) — Step-by-step explanation of how the project works.

If you later want to replace or mirror the external links with an embedded GitHub video or local file, use one of the options below:

### Option 1: GitHub Native Video Embed (Recommended)
1. Push this repository to GitHub.
2. Open `README.md` in GitHub's web editor (`Edit file`).
3. Drag and drop your `.mp4` or `.mov` demo video directly into the **Demo Video** section.
4. GitHub automatically uploads the video to `github.com/user-attachments/assets/...` and embeds an interactive player without bloating your Git history.

### Option 2: External Hosting (YouTube / Loom / Google Drive)
Upload your walkthrough video externally and update the **Demo Video** section in `README.md` with a clickable preview badge or link:

```markdown
[![Watch Demo Video](assets/workflow-architecture.png)](https://your-video-url)
```

### Option 3: Commit Directly to `assets/`
If your video is compressed (under ~25 MB, e.g., `assets/demo.mp4` or `assets/demo.gif`), copy it into this directory and reference it in `README.md`. For files larger than 50 MB, configure [Git LFS](https://git-lfs.com/) before committing:

```bash
git lfs install
git lfs track "assets/*.mp4"
git add .gitattributes assets/demo.mp4
```
