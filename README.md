# awx-network-ee

This now uses the updated ansible-builder v3 refactor.

This new version of ansible-builder addresses a lot of the issues with not being able to build ansible execution environments if you are using a custom built image with your internal package repos.

## Building

```bash

# Optional: set up venv if you run:
python -m venv .venv
source .venv/bin/activate

# Install prereq
pip install ansible-builder invoke

# Build (this may take a couple of minutes)
ansible-builder build -t awx-network-ee:latest -v 3
```

## Python packages

Two files decide which Python packages the image contains:

- `dependencies/requirements.txt` lists the packages we ask for, each at an exact version.
- `dependencies/constraints.txt` lists every package in the image, including the ones pulled in by other packages and by the Ansible collections, each at an exact version.

The build sets `PIP_CONSTRAINT` to the constraints file, so every `pip install` in every build stage follows it. A rebuild with no change to the repo gives the same Python packages. The variable is cleared at the end of the build, so `pip install` inside a running execution environment is not constrained.

CI compares the built image with the constraints file and fails on any difference.

### Changing or updating packages

A version in `requirements.txt` that disagrees with `constraints.txt` fails the build. To change a package, add one, or take new versions of everything:

1. Edit `dependencies/requirements.txt` or `dependencies/requirements.yml` as needed.
2. Empty the constraints file, so that pip resolves freely:

   ```bash
   : > dependencies/constraints.txt
   ```

3. Build the image as described under "Building".
4. Write the package list of the new image back, sorted:

   ```bash
   docker run --rm awx-network-ee:latest \
     python3.12 -m pip list --format=freeze --disable-pip-version-check \
     | LC_ALL=C sort > dependencies/constraints.txt
   ```

5. Review `git diff dependencies/constraints.txt`. Every changed line is a version that will change in AWX. Commit the file together with the change that caused it.

To change only a few packages, edit their lines in `constraints.txt` by hand instead of emptying it, and let the CI check confirm the result.

## Base image

`base/Containerfile` defines `ghcr.io/upheadsno/awx-network-ee-base`: CentOS Stream 9 with every system package the execution environment needs already installed. An EE built on it installs no system package from the live CentOS repositories, so its system packages are those of the base image.

The package list in the Containerfile comes from three places: what `execution-environment.yml` installs itself (`curl`, `python3.12`), `dependencies/bindep.txt`, and the runtime entries in the `bindep.txt` files of the Ansible collections. A change to any of them may need a change to the list.

The EE does not use the base image yet. It still builds from `quay.io/centos/centos:stream9`.

### Publishing a new base image

1. In GitHub, open Actions, select "Publish AWX EE base image" and run it on `dev`.
2. The job pushes `ghcr.io/upheadsno/awx-network-ee-base:YYYYMMDD` and shows the image reference with its digest in the job summary.

Each run builds from the current upstream image and repositories, so two runs give different images. Refer to the image by digest, not by the dated tag: a second run on the same day moves the tag.
