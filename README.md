# baremetal-images

Prebaked Baremetal Linux runner VM images (qcow2), published as GitHub Release assets. A Linux pool's `image` points at a release asset URL here; the agent caches it and boots a CoW overlay, and its idempotent cloud-init skips installs because Docker + the CI toolchain + the pinned runner are baked in (VMs register in seconds). Built by `agent-linux/build-runner-image.sh` in the cider repo. Public on purpose: no secrets, fetched over plain HTTPS.
