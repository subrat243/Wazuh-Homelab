# Wazuh Low-RAM Optimization & Tuning Guide

Tuning a single-node Wazuh server (indexer + manager + dashboard) to run reliably on **4 GB RAM** in a resource-constrained virtual lab with 3 to 4 agents and a pfSense firewall.

---

## Lab Overview

| Item | Detail |
|---|---|
| Host RAM | 8 GB |
| Wazuh server VM | 4 GB (Ubuntu, all-in-one install) |
| Agent VM 1 | 0.5 GB |
| Agent VM 2 | 1 GB |
| pfSense VM | 0.5 to 1 GB |
| Agents monitored | 3 to 4 |

**Problem:** By default, the Wazuh indexer and manager consume roughly 3 GB out of the 4 GB allocation. Most of this overhead is the indexer's default JVM heap allocation rather than actual event workload.

---

## 1. Memory Budget

| VM | RAM |
|---|---|
| Wazuh Server | 4 GB (or 3.5 GB if the host starts swapping) |
| Agent VM 1 | 0.5 GB |
| Agent VM 2 | 1 GB |
| pfSense | 0.5 GB (1 GB only with Snort/Suricata/pfBlockerNG) |
| **Total** | **6 to 6.5 GB** |

### Guidelines:
- Keep at least **1.5 GB free on the host** while all VMs are running.
- If the host starts swapping, reduce the Wazuh VM memory allocation first.
- Use **fixed memory**: disable Hyper-V Dynamic Memory and hypervisor memory ballooning. The OpenSearch/JVM engine does not handle dynamic memory reclaim well.
- Avoid resource-intensive pfSense packages (Snort, Suricata, pfBlockerNG, ntopng) within this memory envelope.

---

## 2. Wazuh Indexer Tuning

### 2.1 Limit JVM Heap Allocation (High Impact)

Edit `/etc/wazuh-indexer/jvm.options`:

```text
-Xms768m
-Xmx768m
```

- Keep `Xms` and `Xmx` identical.
- `512m` works for very light testing; `768m` provides higher stability under bursting alerts.
- Total memory footprint will settle at roughly heap + 300 to 500 MB.

Restart the indexer:
```bash
sudo systemctl restart wazuh-indexer
```

### 2.2 Single Shard, No Replicas

A single-node lab cluster does not require replicas, and fewer shards consume significantly less heap:

```bash
curl -k -u admin:<password> -X PUT "https://localhost:9200/_template/wazuh-low" \
 -H 'Content-Type: application/json' -d '
{
  "index_patterns": ["wazuh-alerts-*", "wazuh-archives-*"],
  "order": 1,
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 0
  }
}'
```

Update existing indices:
```bash
curl -k -u admin:<password> -X PUT "https://localhost:9200/wazuh-alerts-*/_settings" \
 -H 'Content-Type: application/json' -d '{"index":{"number_of_replicas":0}}'
```

### 2.3 Retain 7 to 14 Days of Telemetry

Configure an ISM (Index State Management) policy in the dashboard under **Index Management** to prune old indices, or manually purge aged indices:

```bash
curl -k -u admin:<password> -X DELETE "https://localhost:9200/wazuh-alerts-4.x-2025.01.*"
```

---

## 3. Wazuh Manager Tuning

### 3.1 Disable Unused Modules

In `/var/ossec/etc/ossec.conf`, disable modules not needed for the lab:

- `vulnerability-detection` (heavy memory and disk I/O on manager and indexer)
- `open-scap`, `osquery`, `docker-listener`
- Cloud integrations (AWS, Azure, GCP)
- Increase the `syscheck` `<frequency>` to `43200` seconds (12 hours) or higher

### 3.2 Raise Alert Threshold

In the `<alerts>` section of `ossec.conf`, raise `<log_alert_level>` to **5 or higher** so only actionable events are indexed into OpenSearch.

### 3.3 Reduce Worker Threads

In `/var/ossec/etc/local_internal_options.conf`:

```text
analysisd.event_threads=1
analysisd.syscheck_threads=1
analysisd.rootcheck_threads=1
analysisd.sca_threads=1
analysisd.hostinfo_threads=1
analysisd.winevt_threads=1
analysisd.rule_matching_threads=1
analysisd.dbsync_threads=1
remoted.worker_pool=1
wazuh_db.worker_pool_size=1
```

Restart the manager:
```bash
sudo systemctl restart wazuh-manager
```

---

## 4. Dashboard and Filebeat

Cap the Node.js heap limit in `/etc/wazuh-dashboard/node.options`:

```text
--max-old-space-size=512
```

Filebeat is lightweight and generally requires no adjustment.

---

## 4.1 Disable the Indexer Performance Analyzer (Optional)

The OpenSearch Performance Analyzer plugin collects performance metrics for monitoring tools. It is not needed in a single-node lab, and it runs an extra Java agent process that uses memory.

### Step 1: Check whether it is installed
Some Wazuh indexer builds may not include it:

```bash
sudo /usr/share/wazuh-indexer/bin/opensearch-plugin list
ps aux | grep -i performance-analyzer | grep -v grep
```

If `opensearch-performance-analyzer` is not in the plugin list and no process shows up, there is nothing to disable. Skip the rest.

### Step 2: Stop the indexer

```bash
sudo systemctl stop wazuh-indexer
```

### Step 3: Remove the plugin

```bash
sudo OPENSEARCH_PATH_CONF=/etc/wazuh-indexer \
  /usr/share/wazuh-indexer/bin/opensearch-plugin remove opensearch-performance-analyzer
```

### Step 4: Start the indexer and verify

```bash
sudo systemctl start wazuh-indexer
sudo /usr/share/wazuh-indexer/bin/opensearch-plugin list
ps aux | grep -i performance-analyzer | grep -v grep
free -h
```

The plugin should no longer be listed, the extra process should be gone, and the indexer should show slightly lower memory use.

### Operational Notes:
- Expect a modest saving (tens of MB up to roughly 100 to 200 MB), not a dramatic one. The JVM heap setting in Section 2.1 matters far more.
- A Wazuh indexer package upgrade may reinstall the plugin. Re-check after upgrading.
- To restore it, reinstall the plugin with `opensearch-plugin install` using the version matching your indexer, or reinstall the `wazuh-indexer` package.
- Take a VM snapshot before removing plugins so you can roll back easily.

---

## 5. Configure Swap as a Safety Net

Swap acts as a safety cushion against OOM termination, not a substitute for physical RAM:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
sudo sysctl vm.swappiness=10
```

> [!NOTE]
> If swap is enabled, ensure `bootstrap.memory_lock: false` is configured in `/etc/wazuh-indexer/opensearch.yml` so the indexer does not abort on unallocated locked memory.

---

## 6. Apply Configuration Changes

Restart all Wazuh core services:

```bash
sudo systemctl restart wazuh-indexer wazuh-manager filebeat wazuh-dashboard
```

---

## 7. Expected Resource Allocation

| Component | Approximate RAM |
|---|---|
| Wazuh Indexer | 1.1 to 1.3 GB |
| Wazuh Manager | 400 to 600 MB |
| Wazuh Dashboard | 400 to 500 MB |
| Filebeat + OS base | ~300 MB |
| **Total Target** | **~2.3 to 2.7 GB** |

Verify memory usage:
```bash
free -h
ps aux --sort=-%mem | head -5
```

---

## 8. Ingesting pfSense Logs via Syslog (Agentless)

Using agentless syslog ingestion avoids installing an agent directly on pfSense and conserves firewall memory:

1. In pfSense, navigate to **Status** > **System Logs** > **Settings**.
2. Enable **Remote Logging**.
3. Set the remote server destination to `10.30.30.10:514` (UDP) and select **Firewall Events**.
4. In `/var/ossec/etc/ossec.conf` on the Wazuh Manager, define:

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>10.30.30.1</allowed-ips>
</remote>
```

5. Restart the manager:
```bash
sudo systemctl restart wazuh-manager
```

Wazuh includes native pre-built decoders for pfSense `filterlog`, enabling automatic rule processing for firewall traffic without custom rules. Because firewall traffic is verbose, keep `<log_alert_level>` at 5+ and set index retention to 7 days.

---

## 9. Scaling & Growth Considerations

- **3 to 4 Agents**: Comfortably supported on 4 GB after applying this tuning profile.
- **5 to 10+ Agents**: 4 GB will experience performance bottlenecks regardless of tuning. Migrate the indexer to a dedicated VM or allocate at least 8 GB RAM to the all-in-one instance.
- **Host Headroom**: If the physical host has available memory, allocating 4.5 to 5 GB to the Wazuh VM with a 1 GB JVM heap (`-Xms1g -Xmx1g`) provides extra burst stability.

---

## Tuning Checklist

- [ ] Indexer heap configured to 768m (`-Xms768m -Xmx768m`)
- [ ] Single shard, zero replicas template applied
- [ ] Retention policy configured (7 to 14 days)
- [ ] Unused manager modules disabled in `ossec.conf`
- [ ] `log_alert_level` set to 5 or higher
- [ ] Dashboard Node heap capped at 512 MB
- [ ] Performance Analyzer plugin removed (if present)
- [ ] 2 GB swapfile provisioned with `vm.swappiness=10`
- [ ] Fixed memory assigned on all hypervisor VMs (ballooning disabled)
- [ ] pfSense syslog forwarding configured to port 514/UDP
- [ ] At least 1.5 GB memory left free on physical host
