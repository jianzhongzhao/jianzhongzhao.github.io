# Zhao Group

Academic website hosted on GitHub Pages. Pages: Home, Publications, People, Download.

## Update slideshow images
Open `slides/` in GitHub, choose **Add file → Upload files**, upload images and commit. Supported: JPG, JPEG, PNG, WebP, GIF, AVIF. Files play in filename order, every five seconds. Use landscape images, ideally around 3:1. Remove the sample cover images when replacing them with research photographs.

## Upload downloadable files
Open `downloads/` in GitHub, choose **Add file → Upload files**, and commit. Alternatively use **Upload files (administrator)** on the Download page. GitHub login with write access is required; visitors can download published files. Public uploads are not enabled.

## Automatic folder lists
GitHub Pages builds `folder-data.json` with Jekyll from the two folders on every deployment. No API keys or manual list editing are needed. Do not add `.nojekyll`. Uploading to a local folder alone does not publish: commit/upload the files to the GitHub repository.

## Edit content
Edit index.html, people.html, publications.html, or download.html. Inline CSS keeps each page styled independently. style.css is a reference copy; synchronize it if changing layout.

## Publication PDFs and videos
Upload files into `papers/`. See papers/README.md for each publication ID. Missing files produce no buttons.
