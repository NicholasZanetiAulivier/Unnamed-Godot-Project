# Docs Guide
`docs` is split into 2 different directories, `docs/word` and `docs/dev`. The following table details the difference between the two directories.
|Folder|FileType|Purpose|Examples|
|---|---|---|---|
|`word/`|`.docx`|User friendly documentation about the development process and game idea.|User Guide, Dev Blog, Dev Schedules|
|`dev/`|`.md`, `.html`|Technical reference of the project for developers|Dialog Format Documentation, Interaction Flowchart, Build Guide|

## Development
Other than inline documentations in the form of code comments and comment blocks, any technical documentation should be written exclusively in this folder. Commits that only affect documentation (including changes in `docs`, inline comments, and comment blocks) should be merged with the `docs` branch, before doing a merge PR to `main`. Program and asset development is out of scope of the `docs` branch, so prefer using other branches for those.

## Future Improvements
- a `wiki` folder to document `word` and `dev` in a wiki format.