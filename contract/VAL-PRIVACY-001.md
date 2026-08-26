# VAL-PRIVACY-001: Trackio defaults to repository-local storage

Surface: cli.
Needs: repository `.gitignore`, documented Trackio flow, and the official Trackio environment-variable and tracking documentation.
Behavior: The default documented shell sets `TRACKIO_DIR` to the ignored repository-local `.trackio` directory and clears `TRACKIO_SPACE_ID`, `TRACKIO_SERVER_URL`, and `TRACKIO_WRITE_TOKEN`; remote logging and sync remain outside this mission and require a separate future decision.
Evidence: README inspection; a value-safe shell probe proving the three routing/token variables are absent and `TRACKIO_DIR` resolves inside the repository; `.trackio` ignore output; official oracle at `https://huggingface.co/docs/trackio/en/environment_variables` and `https://huggingface.co/docs/trackio/en/track`.
Fail: Inherited remote routing remains active, storage resolves outside the repository, `.trackio` is tracked, or validation prints a token/value.
Scope: No remote Trackio, Hugging Face Space, external-service, or deployment validation.
