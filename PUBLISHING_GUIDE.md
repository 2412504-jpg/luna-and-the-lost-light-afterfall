# Publishing guide

The files in this folder are release documentation, not part of the
playable ZIP. Publishing is a manual action; this package has not been
uploaded or published.

## Before publishing

1. Review the player guide, known limitation, licence, and third-party
   notices.
2. Confirm you have authority to distribute the game and each bundled
   third-party asset under its applicable licence.
3. Keep the playable ZIP intact. Do not remove runtime files, `LICENSE`,
   `ThirdParty/`, or the in-game credits.
4. Verify the archive name, size, and SHA-256 against `TESTING.md`.
5. Do not include internal verification logs, development credentials,
   personal data, save files, or the Unity source project.

## GitHub Releases

1. Create a public repository for the project.
2. Add `README.md`, `RELEASE_NOTES.md`, `TESTING.md`, and this guide to the
   repository root. Also include the game `LICENSE` and `ThirdParty/`
   notices at the root so the landing page's licence and credits references
   resolve.
3. Keep the playable ZIP out of repository history; upload it only as a
   release asset.
4. Create a release for tag `v1.0` and title it
   **Luna & the Lost Light: Afterfall v1.0 — Windows**.
5. Use `RELEASE_NOTES.md` for the release description.
6. Attach only
   `Luna-and-the-Lost-Light-Afterfall-v1.0-Windows.zip` as the playable
   Windows build. Confirm the uploaded file is below GitHub's 2 GB
   per-release-file limit.
7. Publish the release, then verify the download and its SHA-256 from the
   release page.

## itch.io

1. Create a project page titled **Luna & the Lost Light: Afterfall** and
   describe it as a downloadable Windows game.
2. Upload the same ZIP as a Windows downloadable build. Do not select
   browser-play/HTML5 for this Windows executable.
3. Provide the version, x64 Windows / Direct3D 11 platform details,
   installation instructions, controls, and known limitation from the
   player guide.
4. Add screenshots or a cover image captured from material you have the
   rights to use. Set the project page, pricing, and visibility according
   to your own release choices.
5. Save or publish the page, then download the build once to verify that
   the uploaded archive extracts and launches as expected.
