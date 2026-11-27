# Distribution on TOS privacy policy

The NAS administrator operates the instance and controls access, application data, logs, and backups.

## Processing and storage

The registry stores image layers, configurations, manifests, and repository tags pushed by Docker or OCI clients. Images may contain software, build metadata, or private files supplied by their publishers. Registry access logs may record client addresses, requests, timestamps and response statuses. Image storage resides in the TOS application data directory mounted at `/var/lib/registry`.

## Sharing and external services

By default the API listens on the NAS loopback port. Local clients who can reach it can push images and fetch their content. The default configuration has trace export and pull-through caching disabled. Installation and updates can contact the TOS platform, GitHub Releases, and Docker Hub to download the package and its image. The NAS administrator controls additional access, TLS and integrations.

## Retention and data requests

Image content remains in the application data directory until the administrator deletes it using the Registry maintenance process or removes the directory. The NAS administrator controls access to registry contents, retention of logs and backups, and correction and deletion requests. To delete an entire instance, verify the app data directory and the TOS uninstall data options before removal.

Store images only when authorized and restrict the registry to its intended clients. For packaging issues, use this repository's issue tracker and omit private image names, credentials, and unredacted logs.
