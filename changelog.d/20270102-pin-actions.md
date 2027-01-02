### Security

- The build workflow, `.github/workflows/main.yml`, pins every action to a full commit SHA, so a moved tag can't change
  the code it runs.
