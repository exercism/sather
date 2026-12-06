# Tests

First go to the exercise's directory.
`exercism download` prints where it put the exercise, for example:

```shell
cd ~/exercism/sather/hello-world
```

Then run:

```shell
exercism test
```

If your Exercism CLI says it can't run Sather tests, run this instead:

```shell
podman run --rm --network none -v .:/solution:ro,Z --entrypoint /opt/test-runner/bin/run-local.sh docker.io/exercism/sather-test-runner
```

You need Podman and the Sather image: see [Installation][installation].
For now, testing locally is only supported on x86-64 Linux.

[Testing on the Sather track][tests] explains more.

[installation]: https://exercism.org/docs/tracks/sather/installation
[tests]: https://exercism.org/docs/tracks/sather/tests
