Title: Next.js Static (output: "export")
Context: Front-end framework for website portfolio serving static pages.
Decision: Exporting plain static files, thus cheap computation. Compatible with React server components. Great for S3 hosts. Also, the minigame will run entirely within the browser.
Consequences: Rebuilds are needed for new content, perhaps only an issue for the proposed minigame leaderboard.
Date: 2026-12-20