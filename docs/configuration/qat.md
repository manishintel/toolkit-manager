# Intel® QAT TLS Offload for the Gateway — Quick Guide

[← Docs index](../README.md)

Intel® QuickAssist Technology (QAT) is a crypto and compression accelerator built into many Intel® Xeon® processors. Toolkit Manager can use it for one job: the **RSA signing in every new TLS connection at the gateway**. With QAT on, that work runs on the QAT devices instead of the gateway's CPU cores.

> [!NOTE]
> Off by default. It helps only when the gateway sees **many new TLS connections per second** (from about 2,000 per second, see [When to turn it on](#3-when-to-turn-it-on)). At light load it adds about 1 ms to each new connection, so leave it off unless your load needs it.

Two terms used throughout:

- **VF (virtual function)**: a slice of a QAT device that a pod can use. Each QAT device offers up to 16 VFs.
- **Crypto and compression devices**: QAT devices run either crypto or compression work. This feature uses **only the crypto devices** and leaves the compression devices untouched, so other compression users on the same hosts keep them.

---

## 1. What it does

```mermaid
flowchart LR
  U[Users and API clients] -- "new TLS connection" --> GW[Gateway<br/>Envoy, envoy-qat image]
  GW -- "RSA signing" --> QAT[(QAT crypto VFs)]
  GW -. "fallback when QAT is missing" .-> CPU[(Gateway CPU)]
  GW --> S[Services]
```

Turning it on does three things:

1. **`intel_qat` component** (platform layer): installs the Intel QAT device plugin on the nodes that Node Feature Discovery labels as having QAT. On those nodes it enables VFs on the **crypto** QAT devices only and offers them to pods as `qat.intel.com/cy`.
2. **Gateway image**: the gateway's Envoy runs from the `envoy-qat` image (`images/envoy-qat`): Envoy contrib with the QAT key provider, plus Intel `qatmgr` started inside the container. The gateway pod requests its VFs from the device plugin. It stays non-root and is not privileged.
3. **Key provider on every certificate**: an `EnvoyPatchPolicy` adds the QAT key provider to every certificate the gateway serves (platform certificates and every ListenerSet certificate). It is updated when a solution is published or removed. `fallback: true` keeps TLS on the CPU if QAT is not available.

## 2. Requirements

| Need | Detail |
|---|---|
| QAT on the gateway nodes | Intel Xeon with QAT (for example PCI `8086:4944`, 4xxx / 402xx family) on the nodes that run the gateway (the control-plane nodes on Kubernetes), with the kernel QAT driver and firmware loaded. Check with `ls /sys/bus/pci/drivers/4xxx` |
| Node Feature Discovery | The `node_feature_discovery` component (installed by default) |
| Kubernetes | Not OpenShift. Envoy Gateway's `EnvoyPatchPolicy` API (on by default) |
| `envoy-qat` image | Built from `images/envoy-qat` and pushed to a registry your nodes can pull from. Its Envoy version must match the gateway's Envoy (1.40.2) |
| Free VFs | `gateway_qat_vfs` per gateway pod, **twice that during a rollout** (the new pod starts before the old one stops) |

## 3. When to turn it on

Measured on the live gateway: one Intel® Xeon® 6 server, Envoy 1.40.2, RSA-2048 certificates, 4 VFs, 32 Envoy workers. Each row holds a fixed rate of new TLS connections for 20 s (median of 2 runs).

| New TLS connections per second | Gateway cores, QAT off → on | Latency p50, off → on | Latency p99, off → on |
|---|---|---|---|
| 100 | 0.18 → 0.07 | 2.62 → 3.57 ms | 5.16 → 5.88 ms |
| 1,000 | 1.01 → 0.47 | 2.25 → 3.24 ms | 3.42 → 3.96 ms |
| 5,000 | 4.82 → 2.19 | 2.17 → 2.95 ms | 3.46 → 3.62 ms |
| 10,000 | 9.38 → **3.85** | 2.10 → 2.50 ms | 3.60 → **3.17 ms** |
| 20,000 | 18.70 → **7.75** | 1.99 → 2.38 ms | 5.02 → **3.47 ms** |
| 30,000 | 28.68 → **12.70** | 1.87 → 2.31 ms | 5.71 → 6.03 ms |

**Which setting to use:**

| Peak new TLS connections per second at the gateway | Setting |
|---|---|
| Below about 2,000 | **Off** (default). QAT saves under 1 core and adds about 1 ms to each new connection |
| About 2,000 to 10,000 | **On if CPU cores are short**. Saves 1 to 5.5 cores; p50 +0.4 to 0.8 ms, p99 about the same |
| Above 10,000 | **On**. Saves 5.5 to 16 cores; p50 +0.4 ms, p99 the same or better |

What to know before you decide:

- **Count new connections, not requests.** Clients that keep connections open (HTTP keep-alive, HTTP/2) or resume TLS sessions make far fewer full handshakes than requests. Envoy's `ssl.handshake` counter shows the real rate.
- **The gain is for RSA keys.** QAT takes over the RSA signing. ECDSA P-256 certificates are cheap on the CPU already, so QAT adds little for them. Stronger RSA keys (3072, 4096) and client certificates gain more than RSA-2048.
- **Results may vary.** These numbers come from one server and one setup. Speed depends on your hardware, settings, certificates and traffic. Measure with your own load before you turn it on in production.

## 4. Turn it on

### 4.1 Build and push the image

```bash
docker build -t <registry>/envoy-qat:1.40.2-qatlib26.02.0 images/envoy-qat
docker push <registry>/envoy-qat:1.40.2-qatlib26.02.0
```

The build verifies the Intel `qatlib` source against a fixed commit. `images/envoy-qat/NOTICE` lists the licences.

### 4.2 Set the switch

In `env/<name>/global_config.yaml`:

```yaml
intel_qat_enabled: true
gateway_qat_enabled: true
gateway_qat_image: "<registry>/envoy-qat:1.40.2-qatlib26.02.0"
```

### 4.3 Install

```bash
./toolkit_manager.sh install intel_qat --only --env <name>
./toolkit_manager.sh install gateway --only --env <name>
./toolkit_manager.sh validate gateway --only --env <name>
```

Before it changes anything, the gateway install checks four things: the settings, that this is not OpenShift, that the `EnvoyPatchPolicy` API is on, and that every gateway node has enough free `qat.intel.com/cy`. The new gateway pod starts and becomes ready before the old one stops, so HTTPS stays up.

## 5. Settings

| Setting | Default | What it does |
|---|---|---|
| `intel_qat_enabled` | `false` | Installs the `intel_qat` component (device plugin, crypto VFs) |
| `intel_qat_allocation_policy` | `balanced` | How the plugin picks VFs for a pod: `balanced` takes one from each QAT device first, `packed` fills one device first, `""` leaves it to the kubelet. `balanced` gave about 8% more peak handshakes |
| `intel_qat_max_devices` | `128` | Most VFs the plugin offers per node (the plugin's own default, 64, hides some on hosts with many QAT devices) |
| `intel_qat_device_gid` | `4944` | Group that owns the VF device files; the gateway pod joins it |
| `gateway_qat_enabled` | `false` | The gateway switch |
| `gateway_qat_image` | `""` | The `envoy-qat` image (required when on) |
| `gateway_qat_vfs` | `4` | QAT VFs per gateway pod. 16 VFs gave no more speed in our tests and used more CPU |
| `gateway_qat_concurrency` | `32` | Envoy worker threads while QAT is on. 16 and 32 were best; 64 halved the peak; `0` (one per CPU) cost more CPU per connection |
| `gateway_qat_poll_delay` | `0.001s` | How long Envoy waits before collecting a QAT result. 1 ms is the minimum; it is the source of the light-load latency |

## 6. Check it

`./toolkit_manager.sh validate gateway --only --env <name>` checks, with QAT on:

- every gateway pod runs the `envoy-qat` image with `gateway_qat_vfs` QAT VFs;
- `qatmgr` is running in each pod and the VFs are visible;
- the key-provider patch is accepted and programmed, and covers every certificate the gateway serves;
- the Envoy logs have no QAT key-provider errors.

With QAT off, it checks that no QAT patch is left and no gateway pod still runs the `envoy-qat` image.

## 7. Turn it off

Set `gateway_qat_enabled: false` and run `./toolkit_manager.sh install gateway --only --env <name>`. The install removes the key-provider patch first and waits for the gateway to receive the plain certificates. Only then does it put back the normal Envoy image. In the other order, the normal image would refuse certificates that still name the QAT provider. In our tests HTTPS stayed up during turn-on and turn-off; once, a single 2-second check failed while the old gateway pod was stopping.

To also remove the device plugin and turn the VFs off on the hosts:

```bash
./toolkit_manager.sh teardown intel_qat --only --env <name>
```

## 8. Limits and troubleshooting

| Symptom or limit | What to do |
|---|---|
| Gateway install stops: not enough `qat.intel.com/cy` | Check `kubectl get node -o jsonpath='{.items[*].status.allocatable}'`. Install `intel_qat` first, or lower `gateway_qat_vfs` |
| Gateway pod stays `Pending` during a rollout | The new pod needs its own VFs while the old one runs. Keep at least twice `gateway_qat_vfs` free |
| Envoy exits at start with a `qatmgr` message | `qatmgr` could not start. Check that the image's `qatlib` version matches the Envoy build (see the Dockerfile) and that the VFs are bound to `vfio-pci` |
| No gain | Check the new-connection rate (section 3) and that `validate` reports the patch on every certificate. Keep-alive traffic makes few handshakes |
| OpenShift | Not supported yet |
| Other QAT uses (gateway compression, Keycloak token signing, image pulls, disk encryption) | Not part of this feature. Each needs its own measurements first |
