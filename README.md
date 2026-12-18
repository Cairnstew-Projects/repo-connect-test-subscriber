# repo-connect-test-subscriber

Subscriber side of the `repo-connect` live test pair in
`Cairnstew-Projects`.

- Trigger: `repository_dispatch` with `event_type: repo-connect.test`
- Workflow: [`.github/workflows/on-repo-connect-test.yml`](.github/workflows/on-repo-connect-test.yml)

The workflow logs the `client_payload` envelope, checks its topic and shape,
and appends the received envelope to the run summary. Trigger it from the
`repo-connect-test-publisher` side (or the `repo-connect` smoke notebook).
