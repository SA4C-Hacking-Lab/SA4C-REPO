# Publishing setup (one time)

1. Create a fine-grained personal access token: GitHub > Settings > Developer settings > Personal access tokens > Fine-grained tokens.
   - Resource owner: `SA4C-Hacking-Lab`
   - Repository access: only `SA4C-REPO`
   - Permissions: Contents = Read and write
2. In the `SA4C-PACKAGES` repository: Settings > Secrets and variables > Actions > New repository secret.
   - Name: `REPO_PUSH_TOKEN`, value: the token.
3. Run "Distro build" in SA4C-PACKAGES with `publish = repo`.
4. Check that the `pub` branch appears here and that `.../pub/repo/dists/stable/InRelease` opens.

## Before real users
The first runs use temporary dev signing keys committed to SA4C-PACKAGES. Replace them with real keys (secrets `GPG_PRIVATE_KEY`, `GPG_KEY_ID`, `BOOTSTRAP_EC_PRIVATE_KEY` in SA4C-PACKAGES) and update the public keys published here. See `distro/docs/SECURITY-LATER.md` in SA4C-PACKAGES.

## Limits
- A single file over 95 MB cannot be published to a git branch. Large packages (compilers, JDK) need `publish = r2` or Releases.
- Every publish force-pushes `pub`, so history of the repository is not kept there; older package versions are kept inside the pool by the build.
