# Contributing to UniVerse India

Thank you for your interest in contributing to **UniVerse India**! Bug reports, improvements, tests, and documentation updates are welcome.

## Development Setup

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/<your-username>/universe-india.git
   cd universe-india
   ```
2. Make your changes on a new branch from `main`.
3. Install dependencies with `npm ci` and start the dev server with `npm run dev`.
4. Verify before opening a pull request:
   ```bash
   npm run lint && npm run build
   ```

## Pull Request Guidelines

- Keep changes focused and well-tested.
- Never commit secrets, API keys, `.env` files, or personal credentials.
- Update `README.md` if you add features or change setup steps.
- Use the [Issue Templates](https://github.com/Avyakta-1/universe-india/issues/new/choose) for bug reports and feature requests.
