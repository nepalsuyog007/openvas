# OpenVAS Docker Quickstart

This repository provisions an OpenVAS (Greenbone Vulnerability Scanner) lab via Docker Compose so you can quickly perform authenticated or unauthenticated vulnerability scans against your infrastructure.

## Prerequisites

- Docker Engine 24.x+ and Docker Compose Plugin
- At least 4 vCPU, 8 GB RAM, 20 GB free disk (for feed updates and reports)
- Inbound access allowed to TCP `443` on the host (operator access)

## Start the Scanner

```bash
git clone https://github.com/nepalsuyog007/openvas.git
cd openvas/
docker compose up -d
```

First start pulls the `mikesplain/openvas` image and launches the Greenbone Security Assistant (GSA) web UI.

### Access the UI

1. Browse to `https://<host-ip>/`
2. Accept the self-signed certificate warning.
3. Log in with default credentials:
   - User: `admin` Password: `admin` OR
   - Password: printed in the container logs (`docker logs openvas | grep "password"`). Change it immediately via **Administration → Users**.

## Configure a Scan Target

1. In GSA, navigate to **Configuration → Targets → New Target**.
2. Provide a descriptive name, e.g., `Prod-Web-01`.
3. Under **Hosts**, enter:
   - Single host: `10.10.5.10`
   - CIDR: `10.10.5.0/24`
   - DNS name list: `web01.example.com,web02.example.com`
   - Upload file with list of IPS
4. (Optional) **Credentials**:
   - SSH: upload a private key or password credential for authenticated Linux scans.
5. (Optional) **Port List**:
   - Use `All IANA TCP` for thorough scans or create a custom list if scope is restricted.
6. Save the target.

## Create a Scan Task

1. Go to **Scans → Tasks → New Task**.
2. Set **Name** (e.g., `Weekly Prod Scan`).
3. Select the target created above.
4. Choose a **Scan Config**:
   - `Full and fast` (default) balances coverage and runtime.
   - `Full and very deep` for exhaustive assessments (requires more time/resources).
5. (Optional) Attach a **Schedule** for recurring scans:
   - Create via **Configuration → Schedules**, then assign to the task.
6. (Optional) Assign **Alerts** for email/webhook notifications when problems are found.
7. Save the task.

## Run a Scan

### Manual trigger

- From **Scans → Tasks**, select the task and click **Start**.
- Monitor progress in the **Status** column; `Running…` transitions to `Done` when complete.

### Scheduled trigger

- Ensure the schedule is active; the task auto-starts per cron definition.

## Review Results

1. After the task finishes, click the **Reports** icon beside the task.
2. Filter findings by severity, host, or CVE.
3. Export reports via **Download → PDF/CSV/HTML** for ticketing or audits.

## Maintenance Tips

- **Feed updates** happen automatically on container start; rerun `docker compose restart openvas` if feeds look stale.
- **TLS certificates**: replace the default self-signed cert by mounting your own into `/var/lib/openvas/CA`.
- **Backups**: persist data by binding `/var/lib/openvas` to a host volume in `docker-compose.yml` if you need long-term history.
- **Stop the lab** when not in use:

  ```bash
  docker compose down
  ```

## Security Considerations

- Restrict UI access with host firewalls or VPN.
- Rotate GSA admin passwords regularly and store them in a secrets manager.
- Always obtain authorization before scanning any network segment.

## Troubleshooting

- **UI unreachable**: confirm container is running (`docker ps`) and no other service binds port 443.
- **Bad credentials**: reset via `docker exec -it openvas gvmd --user=admin --new-password '<NEW_PASS>'`.
- **Slow scans**: adjust scan configs, limit target scope, or allocate more CPU/RAM.
