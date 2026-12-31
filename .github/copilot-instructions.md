# UiPath CI/CD team rules

- Target `.NET 8.0` (`net8.0`) in `project.json` for `UiPath.CLI.Windows` (`uipcli`) compatibility. Never use `net10.0`.
- Never hardcode credentials or file paths. Use GitHub Secrets and Variables for credentials and environment-specific values. The standard UiPath Cloud base URL may be set as `UIPATH_URL` in the workflow. Use the exact OAuth 2.0 scopes `OR.BackgroundTasks OR.Execution OR.Folders OR.Settings.Read`; never use `OR.Default`.
- Follow **Build Once, Deploy Many**: pack the `.nupkg` once and share that same artifact across jobs with `actions/upload-artifact@v4` and `actions/download-artifact@v4`.
- When reviewing `.xaml` files, flag unused variables, missing Try Catch blocks, and hardcoded test values.
