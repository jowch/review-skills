# review-skills has moved

The review skills are now the `review-skills` plugin in
[jowch/skills](https://github.com/jowch/skills#review-skills). To switch:

```bash
claude plugin uninstall review-skills@review-skills
claude plugin marketplace remove review-skills
claude plugin marketplace add jowch/skills
claude plugin install review-skills@jowch-skills
```

Existing installs keep working: the marketplace here installs the plugin from
jowch/skills. The files under `skills/` only point to the new location, for project
instructions that still link to them.

## License

MIT, see [`LICENSE`](LICENSE).
