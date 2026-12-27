# ResumeSuper on GitHub Pages

This is the deployment repository for [ResumeSuper](https://resumesuper.github.io/). Find the editor, Cloudflare Worker, MIT license, [security policy](https://github.com/resumesuper/resume-super/blob/main/SECURITY.md) and issue tracker in [resumesuper/resume-super](https://github.com/resumesuper/resume-super). Keep this origin dedicated to the editor. Other applications served here would share access to the same browser storage.

## Release a reviewed version

1. Follow the [launch guide](https://github.com/resumesuper/resume-super/blob/main/docs/LAUNCH.md). Verify the source CI run. Keep the full approved 40-character commit ID from the public source main branch in `source.sha`.
2. In `resumesuper/resumesuper.github.io`, select GitHub Actions under Settings → Pages. Restrict the `github-pages` environment to protected `main`. Limit write access and require deployment review where available. Keep Cloudflare credentials out of GitHub.
3. When approved, set the Actions repository variable `PAGES_MODE` to `ai` for the configured Worker or `local` for private editing without AI. With the variable absent or set to `off`, the workflow skips deployment. This switch does not take down an existing site.
4. Run **ResumeSuper Pages** manually on `main`. Verify direct visits to the homepage, dashboard and editor. Check PDF download and editable backup recovery with fictional data. Check the optional AI flow only with approval.

For later releases, update the pin through a reviewed change. Set `PAGES_AUTO_UPDATE=true` to enable deployment when that pin changes on main. Source pushes alone never publish. The first push to a new branch cannot trigger publication.

## Recovery

For an AI outage, switch `PAGES_MODE` to `local` and run the workflow. The **Deploy the editor without AI** checkbox also forces a one-time fallback. A frontend rollback does not disable the Worker. Use the separate Worker switch if needed. To roll back a site change, verify draft compatibility first, then revert the source pin to a tested commit and deploy it at the same origin. Keep the affected tab open and save an editable backup before reloading.
