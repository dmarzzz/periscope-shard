# periscope-shard

Prebuilt server binary for running a Periscope private-search shard. One executable, no Python, no pip, no Docker required. Point it at a shard index directory and it serves the oblivious-query API on a single TCP port (default 8101).

A shard node never sees a plaintext query, an embedding, or even which cluster a client routed to. Every request body is uniform LWE ciphertext and the node's only online work is two oblivious matrix-vector products. There are no secrets and no state on the box: the whole privacy argument is that the node *can't* learn anything, so all you need from the host is integrity (which a confidential VM's attestation gives you).

## What you need

1. **The binary**, from [Releases](../../releases). Verify the checksum against `SHA256SUMS`.
2. **A shard index directory**, delivered to you separately (not public). It contains exactly:

   ```
   manifest.json  M_rank.npy  M_url.npy  centroids.npy  rowmap.npy  H_rank.npy  H_url.npy
   ```

## Platform target

`x86_64` Linux with glibc 2.35 or newer: Ubuntu 22.04 / 24.04, Debian 12+, and anything comparable.

That covers **GCP Confidential VMs** out of the box. GCP CVMs are x86_64 only (AMD SEV / SEV-SNP on N2D/C2D/C3D, Intel TDX on C3), so any stock Ubuntu or Debian CVM image just works. No ARM build is published.

## Quick start

```bash
curl -LO https://github.com/dmarzzz/periscope-shard/releases/latest/download/periscope-shard-linux-x86_64
curl -LO https://github.com/dmarzzz/periscope-shard/releases/latest/download/SHA256SUMS
sha256sum -c SHA256SUMS          # must say OK
chmod +x periscope-shard-linux-x86_64
sudo mv periscope-shard-linux-x86_64 /usr/local/bin/periscope-shard

# with your delivered index sitting in ./shard/
periscope-shard ./shard 8101
```

Sanity check from the same machine. You should see JSON with `n_pages`, `n_chunks`, LWE params, and no document inventory:

```bash
curl -s http://127.0.0.1:8101/manifest | head -c 400; echo
```

Usage:

```
periscope-shard <shard-dir> [port]      # port defaults to 8101
env: PERISCOPE_HOST                     # bind address, defaults to 0.0.0.0
```

## Run as a systemd service

```bash
sudo useradd --system periscope
sudo mkdir -p /srv/periscope/shard
sudo cp shard/* /srv/periscope/shard/
sudo chown -R periscope:periscope /srv/periscope

sudo cp periscope-shard.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now periscope-shard
journalctl -u periscope-shard -f        # logs show only ciphertext sizes
```

The unit file in this repo mirrors the hardening the main fleet runs (NoNewPrivileges, ProtectSystem, PrivateTmp).

## Opening the port on GCP

GCP VMs default-deny inbound. Either add a network tag and a rule:

```bash
gcloud compute firewall-rules create periscope-shard \
  --direction=INGRESS --action=ALLOW --rules=tcp:8101 \
  --target-tags=periscope
gcloud compute instances add-tags YOUR_VM --tags=periscope --zone=YOUR_ZONE
```

or open tcp:8101 in the console. Nothing else needs to be reachable.

## Endpoints

| method | path               | returns                                                     |
|--------|--------------------|-------------------------------------------------------------|
| GET    | `/manifest`        | JSON: shard params, routing centroid, LWE seeds/dims        |
| GET    | `/artifact/<name>` | raw `.npy` bytes (centroids, rowmap, H_rank, H_url, A_rank, A_url) |
| POST   | `/rank`            | oblivious ranking matvec over LWE ciphertext                |
| POST   | `/url`             | oblivious record fetch (batched one-hot PIR)                |

All POST bodies and responses are raw little-endian uint32 arrays. Responses carry CORS headers so a browser client can query the shard directly.

## What the binary is

PyInstaller onefile bundle of the same `server.py` + `crypto.py` (numpy, SimplePIR-parameter LWE) that the existing shard fleet runs, built on Ubuntu 22.04 for the glibc floor. Searching is done by the router/client on the searcher's machine; this node only ever answers ciphertext.
