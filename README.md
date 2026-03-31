# human-code

A Claude Code plugin that learns how you write and applies your voice to everything it generates.

Most anti-slop tools work by banning words. "Don't say certainly. Don't use em dashes. Don't start with however." That's restriction prompting — you end up with text that doesn't sound like AI, but doesn't sound like anyone either.

human-code takes the opposite approach. You feed it samples of your real writing, it extracts your voice — sentence length, word choices, tone, rhythm, how you open and close things — and then writes like you.

## How it works

1. Run `/human-code` and paste 3-5 samples of things you've actually written (emails, blog posts, Slack messages, whatever)
2. It builds a voice profile from your samples
3. Everything Claude writes from that point matches your voice

## It adapts to context

Your commit messages shouldn't sound like your blog posts. human-code dials the voice intensity based on what you're writing:

- `/human-code commit` — terse, functional, still you
- `/human-code pr` — more room for your natural tone
- `/human-code email` — sounds most like you
- `/human-code docs` — professional but still recognizably yours
- `/human-code prose` — full voice, no holds barred

Also works with `/hcode` and `/hc` if you're lazy about typing.

## Install

```bash
claude plugin install human-code
```

Or load locally:

```bash
claude --plugin-dir ./human-code-plugin
```

## Why not just use stop-slop?

stop-slop bans em dashes. If you use em dashes constantly, that's a problem. It enforces one opinionated style regardless of who you are or what you're writing.

human-code doesn't have opinions about your writing. Your voice is the style guide.

## License

MIT
