# modsort

Desktop app (Electron, Vue and TypeScript, built with Vite) for sorting, identifying and tagging MR sequences by drag and drop. Sorted files are copied, renamed and structured into a relative location, so they can be processed by BrainLes preprocessing afterwards. The app is in the subfolder `modsort/`, run all commands there.

## Layout
- `modsort/src/`: Vue frontend (`App.vue`, `components/`, `views/`), `modsort/electron/main.ts`: Electron main process with the handlers for file operations, `modsort/electron/preload.ts` and `modsort/preload.cjs`: preload scripts, `modsort/electron-builder.json5`: packaging.

## Commands
```bash
cd modsort
npm i
yarn dev        # starts the app, open the console with cmd+option+i
yarn build --mac --win --linux
```
There is no test suite and no linter configuration.

## Project-specific review points
- The app handles medical image files, possibly with patient information in file names and DICOM headers. Check that nothing is uploaded or sent to a network, that file names are not logged more than needed, and that file operations copy instead of moving or deleting the originals (`copyNii` uses `fs.copyFile`).
- Renaming: check name collisions, overwriting of existing files, and path handling on Windows, macOS and Linux.
- Electron security: `modsort/electron/main.ts` sets `nodeIntegration: false` and `contextIsolation: true`, keep both. The renderer must not get Node access beyond what the preload script exposes, and new `ipcMain` handlers (for example `copyNii`, `createFile`) must validate their arguments, because they receive paths from the renderer.
- Do not comment on formatting.

## Rules for reviews and answers

- This repository is public, so everything you write here is public. Never quote patient data, credentials or private information about people.
- Claude pushes only when a user with write access asks for it with `@claude`. It never pushes to the default branch and never force-pushes. It works on the branch of the pull request, or on a new branch. For a pull request from a fork it pushes to a branch `pr-N` of this repository, not to the fork. A review that nobody asked to fix does not push.
- Report problems that a change introduces and that you checked, with the file and line. Do not comment on formatting (the lint workflow runs black on the repository, which has no Python code). Never write a slash command (a word that starts with `/`) in a comment, because comments can trigger the autoformat workflow.
- Check that a change keeps the documented behavior (README, `modsort/README.md`) consistent.
