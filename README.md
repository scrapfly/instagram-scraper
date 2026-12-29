<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-instagram"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Instagram Scraper for Python. Public posts and comments." width="100%">
  </picture></a>
</p>

# Instagram Scraper for Python

Have a post shortcode? Pass it to `scrape_post`. For comments, use the full post URL with `scrape_post_comments`. You can also list posts by username.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-instagram) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/instagram-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [instagram.py](instagram.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_post` | `url_or_shortcode` | None |
| `scrape_post_comments` | `url` | None |
| `scrape_user` | `username` | None |
| `scrape_user_posts` | `username` | `page_size`, `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_post '{"url_or_shortcode": "URL_OR_SHORTCODE"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_post`

```json
{
  "type": "object",
  "properties": {
    "id": {"type": "string"},
    "shortcode": {"type": "string"},
    "src": {"type": "string"},
    "src_attached": {"type": "array", "items": {"type": "string"}},
    "likes": {"type": ["integer", "null"]},
    "taken_at": {"type": ["integer", "null"]},
    "comments_count": {"type": ["integer", "null"]},
    "captions": {"type": "array", "items": {"type": "string"}},
    "comments": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": {"type": "string"},
          "text": {"type": "string"},
          "owner": {"type": "string"},
          "created_at": {"type": ["integer", "null"]}
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_post_comments</code> · id, text, created_at, owner</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "text": {"type": "string"},
      "created_at": {"type": "integer"},
      "owner": {"type": "string"},
      "owner_id": {"type": "string"},
      "owner_verified": {"type": "boolean"},
      "likes": {"type": "integer"}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_user</code> · name, username, id, bio</summary>

```json
{
  "type": "object",
  "properties": {
    "name": {"type": "string"},
    "username": {"type": "string"},
    "id": {"type": "string"},
    "bio": {"type": "string"},
    "followers": {"type": "integer"},
    "follows": {"type": "integer"},
    "is_private": {"type": "boolean"},
    "is_verified": {"type": "boolean"},
    "is_memorialized": {"type": "boolean"},
    "pronouns": {"type": ["array", "null"]},
    "account_badges": {"type": ["array", "null"]},
    "threads_handle": {"type": ["string", "null"]},
    "profile_image": {"type": "string"},
    "highlights": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": {"type": "string"},
          "title": {"type": "string"},
          "cover_image": {"type": "string"}
        }
      }
    }
  }
}
```

</details>

<details>
<summary><code>scrape_user_posts</code> · id, shortcode, url, media_type</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "shortcode": {"type": ["string", "null"]},
      "url": {"type": "string"},
      "media_type": {"type": ["integer", "null"]},
      "product_type": {"type": ["string", "null"]},
      "caption": {"type": ["string", "null"]},
      "src": {"type": "string"},
      "owner": {"type": ["string", "null"]},
      "owner_id": {"type": ["string", "null"]},
      "carousel_media_count": {"type": ["integer", "null"]}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/instagram-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
