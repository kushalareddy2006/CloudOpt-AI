# CloudOpt AI web application

Download and extract [CloudOpt-V10-source.zip](CloudOpt-V10-source.zip). The archive preserves the directory structure of the saved V10 Unified Resource Manager package. It includes the FastAPI backend, React and TypeScript frontend, tests, sample scenarios, installation scripts and 33 notebooks. The 12 notebooks at the repository root are a selection for browsing.

## Local setup

1. Read START_HERE_V10.md in the extracted folder. For a new installation, see the fresh installation section of START_HERE_V8.md as well. Use a new directory and an empty PostgreSQL database.
2. Configure local paths and secrets using the example environment file. Keep the resulting .env outside version control.
3. Follow the backend and frontend startup commands in the V10 guide. Replace example Windows paths with local directories.

## Scope

The source snapshot excludes generated research charts, tables, stored notebook outputs and local notebook metadata. Research views that load those assets may be incomplete. Live inference requires external model files and data. The V10 snapshot was taken from the saved project archive and has not been verified against the Team 8 OneDrive submission. The Python source was checked for syntax. No end-to-end application test was run for this snapshot.
