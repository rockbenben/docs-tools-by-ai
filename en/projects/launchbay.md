> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# launchbay: self-hosted bookmarks and safe backups

[Project README and source](https://github.com/rockbenben/launchbay)

## Initialize a profile

1. Prepare the data directory as documented for Docker Compose. Set your own LAUNCHBAY_ADMIN_TOKEN before starting; on Linux/NAS set ownership as documented.
2. Open the dashboard, create a profile and PIN, and add two nonsensitive links. Check groups, icons and opening behavior.
3. Create separate profiles for other users. Admin token, personal PIN and API tokens have distinct permissions.
4. Export a profile under Backup and history, keep it separately, and test restoration with an empty test profile.

## Automation and limits

Enable script tokens before using POST /api/v1/batch with expectedRev to prevent stale writes. Use --dry-run for name cleanup. Bookmarks are plaintext JSON on disk; HTTP is suitable only for a trusted LAN. Public access requires TLS and suitable access controls. Follow the documented rebuild procedure for corrupted profiles.
