## Enable secure health probes in container apps
Automatically adds HTTP health probes on projects published as Azure container apps on port 8081 allowing for internal readyness and aliveness checks.
Internal health probes are not exposed to the internet. In run mode this uses the main HTTPS endpoint instead.

Uses `/health/ready` and `/health/alive`.