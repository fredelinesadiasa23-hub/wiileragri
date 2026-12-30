# AgriLearn Hub

A responsive, static learning website starter for Bachelor of Science in Agriculture students. It includes year-level learning notes, a crop explorer, a rice production guide, an agriculture glossary, and interactive practice quizzes.

## Run locally

1. Download and extract the project folder.
2. Open the `agrilearn-hub` folder in Visual Studio Code.
3. Open `index.html` in a browser. You can also use the VS Code Live Server extension for a local preview.
4. The site does not require Node.js, a database, or an API key.

## Publish it online for free with GitHub Pages

1. Create or sign in to a GitHub account.
2. Create a new public repository, for example `agrilearn-hub`.
3. Upload the files in this folder (`index.html`, `styles.css`, `script.js`, and `README.md`) to the repository's root.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Choose the `main` branch and `/ (root)` folder, then save.
7. Wait for GitHub Pages to publish the site. The Pages section will show the public URL.

The website is static, so anyone with the URL can read the lessons and use the quizzes. Quiz best score and completed lessons are saved only in the visitor's own browser using local storage. They are not shared between devices or users.

## Content and curriculum note

The learning topics are organized as a sample four-year pathway. Colleges and universities may arrange subjects differently and may offer different majors or specializations. Students should follow their own institution's approved curriculum and instructor guidance.

The site is an independent learning project, not an official CHED website. The BSA structure is informed by CHED Memorandum Order No. 23, Series of 2021 (Policies, Standards and Guidelines for the Bachelor of Science in Agriculture):

- https://ched.gov.ph/wp-content/uploads/CMO-23-s.-2021.pdf

## Editing the content

- Year-level subject lessons are stored in the `subjects` array in `script.js`.
- Crop profiles are stored in the `crops` array.
- Rice production stages are stored in the `riceStages` array.
- Glossary terms are stored in the `glossary` array.
- Quiz questions are stored in the `questionBank` array.

Review technical, crop-protection, chemical, and production recommendations with reliable local sources and qualified instructors before applying them in actual farm settings.
