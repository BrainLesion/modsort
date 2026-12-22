# modsort

Desktop app (Electron, Vue and TypeScript, built with Vite) for sorting, identifying and tagging MR sequences by drag and drop. Sorted files are copied, renamed and structured into a relative location, so they can be processed by BrainLes preprocessing afterwards. The app is in the subfolder `modsort/`, run all commands there.

## Layout
- `modsort/src/`: Vue frontend, `modsort/electron/`: Electron main process, `modsort/preload.cjs`: preload script, `modsort/ts/`: TypeScript code, `modsort/electron-builder.json5`: packaging.

## Commands
```bash
cd modsort
npm i
yarn dev        # starts the app, open the console with cmd+option+i
yarn build --mac --win --linux
```
There is no test suite and no linter configuration.

## Project-specific review points
- The app handles medical image files, possibly with patient information in file names and DICOM headers. Check that nothing is uploaded, logged or sent to a network, and that file operations copy instead of moving or deleting the originals.
- Renaming: check name collisions, overwriting of existing files, and path handling on Windows, macOS and Linux.
- Electron security: the renderer must not get Node access beyond what `preload.cjs` exposes, and new IPC handlers must validate their arguments.
- Do not comment on formatting.

## Rules for reviews and answers

- This repository is public, so everything you write here is public. Never quote patient data, credentials or private information about people.
- Claude only reviews and answers in this repository, it does not push to branches.
- Report problems that a change introduces and that you checked, with the file and line. Do not comment on formatting: it is done automatically by black (a maintainer comments `/format` on the pull request).
- Check that a change keeps the public API and the documented behavior (README, `docs/`) consistent, and that new behavior has a test.
