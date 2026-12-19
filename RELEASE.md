# OFF-BRAND hub release checklist

Status: private setup. Do not publish until after ICON #5 is released and Angel approves the public launch.

## Before launch

- [ ] ICON #5 is public on Ko-fi and the hub entry links to the exact post.
- [ ] Hub contains only published or explicitly approved material.
- [ ] No draft, early-access, secret, or unpublished canon is in this repository.
- [ ] Latest issue, series folders, search, characters, files, and universe pages are checked on mobile and desktop.
- [ ] Ko-fi and Tumblr links are checked.

## Launch

1. Add the final static site files to the repository root.
2. Change repository visibility to public.
3. In Settings > Pages, set Source to GitHub Actions.
4. Run the Deploy OFF-BRAND hub workflow.
5. Verify https://offbrandverse.github.io/ loads and links work.
6. After launch, add a push trigger for the main branch to the Pages workflow for automatic deploys.
