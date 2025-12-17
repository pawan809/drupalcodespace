# Devcontainer: DDEV + Docker

This devcontainer is configured to install DDEV and allow access to your host Docker daemon via the Docker socket.

Steps to use:

1. In VS Code: *Reopen in Container* (or rebuild the container) so features are applied.
2. After the container starts, verify DDEV is installed:

   ```bash
   ddev --version
   ```

3. Verify Docker CLI can reach the host Docker daemon:

   ```bash
   docker version
   ```

4. From the project folder that contains your Drupal project (e.g., `drupal/`), run:

   ```bash
   ddev config --project-type=drupal11 --docroot=web --project-name=drupal
   ddev start
   ddev launch
   ```

If you see a permission/`permission denied` error when `ddev` talks to Docker, fix it on the host (example):

```bash
sudo chown root:docker /var/run/docker.sock
sudo usermod -aG docker $USER
# then logout/login on the host
```

Notes:
- This setup requires Docker to be installed and running on the host machine; the container talks to it via `/var/run/docker.sock`.
- If you're using GitHub Codespaces or another hosted environment without host Docker access, this approach may not work; you'll need a different approach (remote Docker host or local host install).