# PostgreSQL Observability Stack

A production-grade observability setup for PostgreSQL running in Docker. This stack gives you full visibility into your database (query performance, slow query detection, missing indexes, connection utilisation, and structured logs) all in one place.

Built as a companion to this blog post: [How to Monitor Your PostgreSQL Container Like a Production Engineer](https://blog.545plea.xyz/full-postgresql-observability-in-docker-metrics-logs-and-query-insights)

## Stack

| Tool          | Role                       |
| ------------- | -------------------------- |
| PostgreSQL 18 | Database                   |
| Grafana Alloy | Metrics & log collector    |
| Prometheus    | Metrics storage & querying |
| Loki          | Log aggregation            |
| Grafana       | Visualisation & dashboards |

## Features

- Query-level performance metrics via `pg_stat_statements`
- Slow query detection via `log_min_duration_statement`
- Structured log shipping to Loki with log level extraction
- Pre-configured Prometheus scraping via Grafana Alloy
- 14 day metrics and log retention
- Memory limits on all services
- Dedicated least-privilege exporter user for metrics collection

## Prerequisites

- Docker & Docker Compose installed
- Basic familiarity with PostgreSQL
- Basic familiarity with Prometheus, Grafana and Loki

## Project Structure

```plaintext
postgres_obs/
├── secrets/
│   └── postgres_db_url.txt     # PostgreSQL connection string for the exporter
├── .env                         # Environment variables
├── postgres.conf                # PostgreSQL configuration
├── init-exporter.sh             # Creates exporter user and enables pg_stat_statements
├── prometheus.yml               # Prometheus scrape config
├── loki.yml                     # Loki configuration
├── config.alloy                 # Grafana Alloy collector config
└── docker-compose.yml           # All services
```

## Getting Started

**1. Clone the repository**

```shell
git clone https://github.com/shubomifashakin/postgres_observability
cd postgres-observability
```

**2. Create your `.env` file**

```plaintext
POSTGRES_USER=simple_user
POSTGRES_PASSWORD=password1234
POSTGRES_DB=simple_db
POSTGRES_EXPORTER_PASSWORD=exporter_password1234
HOSTNAME=ubuntu
GRAFANA_ROOT_URL=http://localhost:3000
GRAFANA_ADMIN_PASSWORD=password1234
```

**3. Create the secrets file**

```shell
mkdir -p secrets
echo "postgresql://postgres_exporter:exporter_password1234@postgres_db:5432/simple_db?sslmode=disable" > secrets/postgres_db_url.txt
```

**4. Start the stack**

```shell
docker compose up -d
```

**5. Verify everything is running**

```shell
docker compose ps
```

All containers should show as healthy within 30-60 seconds.

## Connecting Grafana

1. Navigate to `http://localhost:3000` and log in with your configured credentials
2. Add Prometheus as a data source with URL: `http://prometheus:9090`
3. Add Loki as a data source with URL: `http://loki:3100`
4. Import the PostgreSQL dashboard with ID: `9628`

## Verifying the Pipeline

Connect to the database and simulate a slow query:

```shell
docker exec -it postgres_db psql -U simple_user -d simple_db
```

```sql
SELECT pg_sleep(2);
```

Then in Grafana Explore, query Loki:

```logql
{container="/postgres_db", level="log"} |= "duration"
```

You should see the slow query logged with its execution time.

## Key Configuration

| Setting                      | Value   | Purpose                           |
| ---------------------------- | ------- | --------------------------------- |
| `log_min_duration_statement` | 1000ms  | Logs any query exceeding 1 second |
| `pg_stat_statements.max`     | 10000   | Maximum distinct queries tracked  |
| `pg_stat_statements.track`   | all     | Track queries from all users      |
| Metrics retention            | 14 days | Prometheus TSDB retention         |
| Log retention                | 14 days | Loki compactor retention          |

## Security Notes

- The exporter user is granted only `pg_monitor` and `SELECT` on `pg_stat_statements` — no write access
- The PostgreSQL connection string is mounted as a read-only secret, not hardcoded in config
- Grafana anonymous access is disabled by default

## Production Considerations

**Note**: This setup prioritizes learning over security. For production:

- Use strong, unique passwords
- Implement proper secret management

## License

MIT
