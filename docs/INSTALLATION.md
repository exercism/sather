# Installation

The Sather track compiles your code with the same GNU Sather compiler the Exercism website uses.
It comes ready-made in a container image, so you don't need to build or install Sather yourself.

For now, testing locally is only supported on x86-64 Linux.
On all platforms, you can solve the exercises in the online editor on the Exercism website.

## The Exercism CLI

To download exercises, run the tests and submit your solutions, install the [Exercism CLI][cli].

## Podman

Install Podman with your Linux distribution's package manager.
On Ubuntu or Debian:

```shell
sudo apt install podman
```

On Fedora:

```shell
sudo dnf install podman
```

On Arch Linux:

```shell
sudo pacman -S podman
```

On openSUSE Tumbleweed:

```shell
sudo zypper install podman
```

Then download the Sather image:

```shell
podman pull docker.io/exercism/sather-test-runner
```

Run the same command again from time to time to pick up updates.

Once both are installed, see [Testing on the Sather track][tests] for how to run the tests.

[cli]: https://exercism.org/docs/using/solving-exercises/working-locally
[tests]: https://exercism.org/docs/tracks/sather/tests
