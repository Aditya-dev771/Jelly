# How to publish a new blog post

You can do all of this on github.com, even from your phone.

## 1. Write the post

1. Open the repo and go into the `posts` folder.
2. Tap **Add file › Create new file**.
3. Name it with small letters and dashes, ending in `.md`, for example `5-tips-for-better-blog-posts.md`.
4. Write your post. Simple formatting:
   - `## Heading` for a heading
   - `**bold**` for bold text
   - `- item` for a bullet list
   - `[link text](https://example.com)` for a link
5. Tap **Commit changes**.

Don't put the title at the top of the post. It comes from step 2.

## 2. Add it to the list

1. Open `posts/posts.json` and tap the pencil icon to edit it.
2. Add a new entry. The `slug` must match your file name without `.md`:

```json
[
  {
    "slug": "5-tips-for-better-blog-posts",
    "title": "5 tips for better blog posts",
    "date": "2026-12-20",
    "excerpt": "One or two sentences that make people want to read it."
  },
  {
    "slug": "welcome-to-my-blog",
    "title": "Welcome to my blog",
    "date": "2026-12-18",
    "excerpt": "Why I started writing here, and what you can expect from this blog."
  }
]
```

Put a comma between entries, but not after the last one. The date format is year-month-day.

3. Tap **Commit changes**. Your post will be live on the Blog page in 1–2 minutes.

To delete a post, remove its entry from `posts.json` and delete its `.md` file.
