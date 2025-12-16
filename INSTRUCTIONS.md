# Instructions for Completing the Assignment

## Step-by-Step Guide

### 1. Initialize Git Repository

```bash
cd c:\Users\Nitish\MYSELF\short_story_assignment
git init
git add .
git commit -m "Initial commit: Deep Clustering Survey Short Story Assignment"
```

### 2. Create GitHub Repository

1. Go to [github.com](https://github.com) and log in
2. Click "New Repository"
3. Name: `deep-clustering-survey` (or similar)
4. Set to **Public**
5. Don't initialize with README (we already have one)
6. Create repository

### 3. Push to GitHub

```bash
git remote add origin https://github.com/YOUR_USERNAME/deep-clustering-survey.git
git branch -M main
git push -u origin main
```

### 4. Publish Medium Article

1. Go to [medium.com](https://medium.com) and sign in
2. Click "Write" to create a new story
3. Copy content from `medium_article.md`
4. **IMPORTANT:** Rewrite and paraphrase in your own words - do NOT copy-paste directly
5. Add images and visualizations (create your own diagrams)
6. Add tags: `Deep Learning`, `Clustering`, `Machine Learning`, `Data Science`
7. Publish the article
8. Copy the published URL

### 5. Create PowerPoint Slides

1. Open PowerPoint or Google Slides
2. Use the content from `slides/slide_content.md`
3. Create 20-24 slides following the outline
4. Add visualizations:
   - Create clustering diagrams
   - Draw architecture flowcharts
   - Make performance comparison charts
5. Save as `.pptx` in the `slides/` folder
6. Export as PDF as well

### 6. Upload to SlideShare

1. Go to [slideshare.net](https://www.slideshare.net)
2. Create account or sign in
3. Upload your presentation PDF
4. Title: "Deep Clustering Survey: From the Prior Perspective"
5. Add description and tags
6. Copy the published URL

### 7. Record Video Presentation (10-15 minutes)

**Using Zoom:**
1. Open Zoom and start a new meeting (just yourself)
2. Share your screen with the slides
3. Click "Record" → "Record on this Computer"
4. Present your slides, explaining each concept
5. Stop recording when done
6. Find the video in your Zoom recordings folder

**Video Structure (suggested timing):**
- Introduction (1-2 min): What is clustering, why deep clustering
- Six Priors Overview (6-8 min): Explain each prior type
- Results & Ablation (2-3 min): Key benchmark findings
- Conclusion (1-2 min): Takeaways and future directions

**Tips:**
- Speak clearly and at moderate pace
- Explain diagrams as you show them
- Keep within 10-15 minutes

### 8. Upload Video to GitHub

1. Rename video to `presentation_video.mp4`
2. Move to `video/` folder
3. If video is too large (>100MB), use Git LFS or upload to YouTube and link

```bash
git add video/presentation_video.mp4
git commit -m "Add presentation video"
git push
```

**Alternative:** Upload to YouTube (unlisted) and add link to README

### 9. Update README with Links

Edit `README.md` to add your actual links:
- Medium article URL
- SlideShare presentation URL
- YouTube video URL (if applicable)

### 10. Final Push and Verify

```bash
git add .
git commit -m "Add all deliverables and links"
git push
```

**Verify:**
- Open your GitHub repo in incognito browser (not logged in)
- Ensure all files are visible
- Check that README displays correctly

### 11. Submit

1. Copy your GitHub repository URL
2. Add to the class spreadsheet
3. Submit the URL as required

---

## Checklist

- [ ] GitHub repository created and public
- [ ] README.md complete with all information
- [ ] Medium article published (written in your own words)
- [ ] PowerPoint slides created (20-24 slides)
- [ ] Slides uploaded to SlideShare
- [ ] Video recorded (10-15 minutes)
- [ ] Video uploaded to GitHub or YouTube
- [ ] All links updated in README
- [ ] Repository URL submitted to spreadsheet

---

## Important Reminders

1. **DO NOT copy-paste the Medium article** - Rewrite in your own words
2. **Create your own visualizations** - Don't use existing images without permission
3. **Keep video within time limit** - 10-15 minutes
4. **Make repository PUBLIC** - Verify by opening in incognito mode
5. **Test all links** - Ensure Medium, SlideShare, and video links work

---

## File Structure After Completion

```
short_story_assignment/
├── README.md                    ✓ Created
├── INSTRUCTIONS.md              ✓ Created (this file)
├── .gitignore                   ✓ Created
├── 2406.19602v2.pdf            ✓ Original paper
├── medium_article.md            ✓ Draft for Medium
├── slides/
│   ├── slide_content.md         ✓ Slide outline
│   └── deep_clustering.pptx     → Create this
├── images/
│   └── [your diagrams]          → Add your images
└── video/
    └── presentation_video.mp4   → Record and add
```

Good luck with your assignment!
