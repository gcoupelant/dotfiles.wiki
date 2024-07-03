When using WSL, a few tweaks are required.

# DNS

When using Fedora (from https://github.com/WhitewaterFoundry/Fedora-Remix-for-WSL), there's a misconfigured systemd-resolved setting:

In `/etc/systemd/resolved.conf`, the `Cache` entry should be set to `no-negative` to avoid issues with empty DNS responses being cached (see: https://www.hydrogen18.com/blog/preventing-systemd-from-caching-non-existent-domains.html)