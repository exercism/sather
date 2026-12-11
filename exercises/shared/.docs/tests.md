# Tests

First go to the exercise's directory.
`exercism download` prints where it put the exercise, for example:

```shell
cd ~/exercism/sather/hello-world
```

Run the tests with Podman:

```shell
podman run --rm --network none -v .:/solution:ro,Z --entrypoint /opt/test-runner/bin/run-local docker.io/exercism/sather-test-runner
```

You need Podman and the Sather image: see [Installation][installation].
For now, testing locally is only supported on x86-64 Linux.

[Testing on the Sather track][tests] explains more.

[installation]: https://exercism.org/docs/tracks/sather/installation
[tests]: https://exercism.org/docs/tracks/sather/tests
