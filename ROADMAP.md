# Roadmap

Ideas and future directions for gitGlimpse. Community input welcome — open an issue to suggest features.

## Done

- [x] GitHub Action for automatic PR summaries — run gitGlimpse in CI and post context as a PR comment
- [x] Changelog generation from tagged releases — `glimpse changelog` groups commits by Conventional Commits type

## Planned

- [ ] Semantic commit filtering — use LLM classification to distinguish logic changes from code churn
- [ ] Git hook integration — automatically capture context on `git push`, then format on demand

## Under Consideration

- [ ] Slack/Discord integration for posting summaries
- [ ] Custom output templates (user-defined formats)
- [ ] Config profiles (different settings per project)

## Not Planned

- Jira/Linear API integration (branch name ticket extraction is supported instead)
- Team dashboards or manager analytics
- SaaS or hosted version
- User tracking or telemetry

---

Have an idea? Open an [issue](https://github.com/dino-zecevic/gitglimpse/issues).
