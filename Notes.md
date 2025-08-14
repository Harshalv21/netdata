# Notes on Netdata Docker Monitoring

- Netdata updates metrics in real time, with 1-second resolution.
- Good for visualizing system health and Docker container metrics.
- You can customize alerts in `/etc/netdata/health.d` inside the container.
- Logs are normally in `/var/log/netdata/` inside the container, but might be empty if not enabled.
