# fiznaufal GitHub Profile

## Files
- `README.md`: profile README for the special repository `fiznaufal/fiznaufal`.
- `assets/profile-banner.png`: finished banner used in the README.\n- `assets/profile-banner.svg`: editable vector alternative.
- `.github/workflows/snake.yml`: scheduled GitHub Actions workflow that generates light/dark contribution snake SVGs and publishes them to the `output` branch.

## Install
1. Open https://github.com/fiznaufal/fiznaufal.
2. Replace the existing `README.md` with this `README.md`.
3. Upload the complete `assets/` folder into the repository.
4. Add `.github/workflows/snake.yml` at the exact path `.github/workflows/snake.yml`.
5. In repository Settings → Actions → General, ensure workflow permissions allow read and write access if your organization/repository policy requires it.
6. Go to Actions → Generate Contribution Snake → Run workflow.
7. After the first successful run, the workflow creates/updates the `output` branch. The README image URLs then resolve.

## Before publishing
- Replace the LinkedIn and Instagram placeholder URLs in README with your exact profile URLs.
- Verify the skill icons against tools you actively use; remove any inaccurate icons.
- Confirm the Burniva and NaufalTech project descriptions and links.
- If the default branch is not `main`, update the workflow's `push.branches` value.

## Notes
- GitHub profile README repository name must exactly match the account username: `fiznaufal/fiznaufal`.
- GitHub Actions may take a minute or two to generate the first snake.
- Third-party stats/trophy services are external dependencies and may occasionally be unavailable or rate-limited.
