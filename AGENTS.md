Shared rules: /data/p/gcb-agents/README.md

# AGENTS.md

Static APT repository (Sileo/Zebra/apt) for rootless iOS packages (`iphoneos-arm64`, `/var/jb`),
currently `io.gcb.substrate-logger` and `io.gcb.dumpdecrypt` (GCB Decrypt; since 1.3.0 it includes and replaces `io.gcb.debugserver`, whose old versions stay in `debs/`). Not a gcb app: no `gcb.toml`, no build, no process.

## Release a package

1. Drop the `.deb` into `debs/` (keep older versions; clients may pin them).
2. `make generate` (runs `generate-repo.py`: needs `ar`; rewrites `Packages*` and `Release`).
3. Update `sileo-featured.json` / `index.html` if the featured package changed.
4. Commit and push, then publish to uplink, which serves the site (the webroot is a plain copy of the tracked files, owned by `system`):

```bash
rsync -a --exclude .git --exclude AGENTS.md --exclude CLAUDE.md --exclude .agents \
  ./ uplink:/var/www/apt.gcb.io/
```

5. Verify after about a minute: nginx keeps open files and misses for 60 s
   (`open_file_cache_valid 60s`, `open_file_cache_errors on`), so a URL checked
   right after the copy can still show the old file or a 404.

## Serving

- uplink nginx `/etc/nginx/conf.d/apt.gcb.io.conf`, `root /var/www/apt.gcb.io`, `autoindex on`,
  CORS `*` and APT MIME types. Static files: nothing to restart. saskia keeps an older copy
  under the same path that nothing serves (checked 2026-12-03).
- Check drift: compare `sha256sum` of `git ls-files` with the same files on uplink.
- Verify: `curl -sI https://apt.gcb.io/Release` and `.../debs/<file>.deb` (200,
  `application/vnd.debian.binary-package`).
- TLS cert `apt.gcb.io` is not in the `idgcb-certbot` renew list (see saskia.gcb.io AGENTS.md).
