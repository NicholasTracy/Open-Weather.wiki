# Releases

Windows installers are built by GitHub Actions when a version tag is pushed:

```bash
git tag v0.1.1
git push origin v0.1.1
```

That runs the **Release** workflow: typecheck, package the NSIS installer, and publish a GitHub Release with the setup file attached.

You can also run **Actions → Release → Run workflow** to build an installer without publishing a tag.

Current builds are not code-signed. SmartScreen may warn. Signing with Azure Artifact Signing is optional later.

Published files: [github.com/NicholasTracy/Open-Weather/releases](https://github.com/NicholasTracy/Open-Weather/releases)
