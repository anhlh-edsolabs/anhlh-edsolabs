# Repository Migration Notice

This repository (originally at https://github.com/anhlh-edsolabs) has been renamed and moved to https://github.com/anhlh2311.

Please update your bookmarks, remotes, and any references to the new URL.

For more details on GitHub username changes, see [GitHub's documentation](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-user-account-settings/changing-your-github-username).

---

## Migration Steps Guide

If you have cloned repositories, used NPM packages, or referenced content from the old username, follow these steps to update:

1. **Update Git Remotes in Local Clones**:
   - For each cloned repository, run:  
     `git remote set-url origin https://github.com/anhlh2311/<repo-name>.git`  
     Replace `<repo-name>` with the actual repository name.

2. **Update Dependencies and References**:
   - In your projects, search for and replace any hardcoded URLs or references to `anhlh-edsolabs` with `anhlh2311`.
   - For NPM packages published under the old username: Check `package.json` for `repository` fields and update them if needed. Install updated versions from NPM once republished.

3. **Handle Forks and Contributions**:
   - Forks of old repositories should automatically redirect, but update your fork's remote URL as in step 1.
   - Contributions (PRs, issues) will remain intact and redirect to the new location.

4. **NPM-Specific Updates**:
   - If you're using my published NPM packages, run `npm update` after I've republished them under the new username. Monitor for any breaking changes in package metadata.

5. **External Links and Tools**:
   - Update any bookmarks, CI/CD configurations, or API integrations pointing to the old username.
   - Gists and profile links do not redirect—access them via the new username directly.

If you encounter issues, feel free to open an issue in the new repository or contact me.

Updated: January 06, 2026
