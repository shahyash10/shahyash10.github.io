# Yash Shah Blog
1. Create a branch for the post, for example `post/my-topic`.
2. Add a Markdown file under `content/posts/` with `title`, `date`, and `draft: true`.
3. Preview drafts locally with `hugo server -D` while writing.
4. When ready, change `draft: true` to `draft: false`.
5. Before opening a PR, run `hugo --minify --cleanDestinationDir` as a quick build check; GitHub Actions will still do the real deploy.
6. Open a PR into `main`, then merge to publish.
