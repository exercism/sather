# Tests

## The files

Each exercise comes with three Sather files.
For `hello-world` they are:

| File | Holds |
| --- | --- |
| `hello_world.sa` | your solution, class `HELLO_WORLD` |
| `hello_world_test.sa` | the tests, class `HELLO_WORLD_TEST` |
| `exercism_test.sa` | `EXERCISM_TEST`, which the tests include |

The test class's `main` calls your routines and compares what they return with what they should return.
Every test runs; none are skipped.

## Running the tests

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

It compiles and runs the tests with the same compiler the Exercism website uses, in the `exercism/sather-test-runner` image.
See [Installation][installation] for how to set up Podman and download the image.
For now, testing locally is only supported on x86-64 Linux.

If your code doesn't compile, you see the compiler's errors.
Otherwise you see each test's result and a summary, and the command fails if any test failed.

## Runtime checks

The tests are compiled with Sather's runtime checks switched on:

- `pre` and `post` on routines, `assert`, and class invariants
- array bounds
- attribute access through a void reference
- arithmetic overflow

A broken contract stops the whole program at that point, printing the routine and the source line.
It is not an exception: `protect` does not catch it, and no tests after it run.
When that happens, the contract or the code that called it needs fixing, whichever is wrong.

An exception that nothing catches also stops the program, such as the `raise "unimplemented";` in a routine you have not written yet.

## Submitting

Submit only your solution file:

```shell
exercism submit hello_world.sa
```

The tests and `exercism_test.sa` are supplied by Exercism and are not changed by you.

[installation]: https://exercism.org/docs/tracks/sather/installation
