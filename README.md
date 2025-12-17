# drupalcodespace
This is drupal 11 set up on github codespace.

## Devcontainer with DDEV (optional)
This repository includes a `.devcontainer` configuration that installs DDEV and binds the host Docker socket so you can run `ddev` from inside the container.

Quick steps:

1. In VS Code: *Reopen in Container* (or rebuild the container).
2. Verify DDEV: `ddev --version`.
3. From the `drupal/` directory (or your project docroot):
   - `ddev config --project-type=drupal11 --docroot=web --project-name=drupal`
   - `ddev start`

Note: Docker must be installed and running on your host machine. If you get socket permission errors, adjust permissions on `/var/run/docker.sock` on the host or add your user to the `docker` group and relogin.