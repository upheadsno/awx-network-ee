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
