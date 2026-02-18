# tools-python-client

A small directory of embeddable tools for safety and verification.

## Quick start

- [ ] `pip install -e .`
- [ ] Set `HOSTED_SEARCH_URL` and `HOSTED_API_KEY` from the provider's API docs.

```bash
python -c "from tools_python_client.client import HostedClient, normalise; print(normalise(HostedClient().search('me.jpg')))"
```

## When the widget does not show up

- Open the browser console and look for blocked requests to faceseek.online.
- Check that your ad blocker or Content-Security-Policy is not removing the script.
- Make sure you replaced `YOURCODE`, and that the code only contains letters, digits, dash and underscore.
- Read the provider's terms and rate limits before you automate anything.

## The embed

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Elsewhere

Want to see what a face-search demo looks like first? There is a FaceOnLive Space at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

## License

MIT
