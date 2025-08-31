# Cloudflare Prometheus Exporter

This project is built on top of [lablabs/cloudflare-exporter](https://github.com/lablabs/cloudflare-exporter).

A comprehensive Prometheus exporter for Cloudflare that exposes analytics data from Cloudflare's GraphQL API. This exporter provides detailed metrics for zones, workers, load balancers, and more, enabling comprehensive monitoring of your Cloudflare infrastructure.

## 📊 Metrics Overview

The Cloudflare Prometheus Exporter scrapes **33 different metrics** across multiple categories, providing comprehensive visibility into your Cloudflare infrastructure.

```mermaid
graph TB
    A[Cloudflare Prometheus Exporter] --> B[Zone Analytics]
    A --> C[Worker Metrics]
    A --> D[Load Balancer]
    A --> E[Security & Monitoring]
    A --> F[Colocation Data]
    
    B --> B1[Request Metrics]
    B --> B2[Bandwidth Metrics]
    B --> B3[Security & Threats]
    B --> B4[Performance Metrics]
    B --> B5[Detailed Analytics]
    
    C --> C1[Request Counts]
    C --> C2[Error Tracking]
    C --> C3[CPU Performance]
    C --> C4[Duration Metrics]
    
    D --> D1[Pool Health]
    D --> D2[Request Distribution]
    
    E --> E1[Firewall Events]
    E --> E2[Health Checks]
    E --> E3[Logpush Jobs]
    
    F --> F1[Geographic Data]
    F --> F2[Data Center Metrics]
```

## 🎯 Complete Metrics Catalog

### 1. Zone Analytics Metrics (20 metrics)

#### Request Metrics (7 metrics)
| Metric Name | Description | Labels | Type |
|-------------|-------------|---------|------|
| `cloudflare_zone_requests_total` | Total requests per zone | `zone`, `account` | Counter |
| `cloudflare_zone_requests_cached` | Cached requests per zone | `zone`, `account` | Counter |
| `cloudflare_zone_requests_ssl_encrypted` | SSL encrypted requests per zone | `zone`, `account` | Counter |
| `cloudflare_zone_requests_content_type` | Requests by content type | `zone`, `account`, `content_type` | Counter |
| `cloudflare_zone_requests_country` | Requests by country/region | `zone`, `account`, `country`, `region` | Counter |
| `cloudflare_zone_requests_status` | Requests by HTTP status code | `zone`, `account`, `status` | Counter |
| `cloudflare_zone_requests_browser_map_page_views_count` | Page views by browser family | `zone`, `account`, `family` | Counter |

#### Bandwidth Metrics (5 metrics)
| Metric Name | Description | Labels | Type |
|-------------|-------------|---------|------|
| `cloudflare_zone_bandwidth_total` | Total bandwidth in bytes | `zone`, `account` | Counter |
| `cloudflare_zone_bandwidth_cached` | Cached bandwidth in bytes | `zone`, `account` | Counter |
| `cloudflare_zone_bandwidth_ssl_encrypted` | SSL encrypted bandwidth in bytes | `zone`, `account` | Counter |
| `cloudflare_zone_bandwidth_content_type` | Bandwidth by content type | `zone`, `account`, `content_type` | Counter |
| `cloudflare_zone_bandwidth_country` | Bandwidth by country/region | `zone`, `account`, `country`, `region` | Counter |

#### Security & Threat Metrics (3 metrics)
| Metric Name | Description | Labels | Type |
|-------------|-------------|---------|------|
| `cloudflare_zone_threats_total` | Total threats per zone | `zone`, `account` | Counter |
| `cloudflare_zone_threats_country` | Threats by country/region | `zone`, `account`, `country`, `region` | Counter |
| `cloudflare_zone_threats_type` | Threats by threat type | `zone`, `account`, `type` | Counter |

#### Performance Metrics (2 metrics)
| Metric Name | Description | Labels | Type |
|-------------|-------------|---------|------|
| `cloudflare_zone_pageviews_total` | Total page views | `zone`, `account` | Counter |
| `cloudflare_zone_uniques_total` | Unique visitors | `zone`, `account` | Counter |

#### Detailed Request Analytics (3 metrics)
| Metric Name | Description | Labels | Type |
|-------------|-------------|---------|------|
| `cloudflare_zone_requests_origin_status_country_host` | Origin status by country/host (non-cached) | `zone`, `account`, `status`, `country`, `host` | Counter |
| `cloudflare_zone_requests_status_country_host` | Edge status by country/host | `zone`, `account`, `status`, `country`, `host` | Counter |
| `cloudflare_zone_requests_origin_status_path_host` | Origin status by path/method/host | `zone`, `status`, `path`, `method`, `host` | Counter |

### 2. Colocation Metrics (3 metrics)

| Metric Name | Description | Labels | Type |
|-------------|-------------|---------|------|
| `cloudflare_zone_colocation_visits` | Visits per Cloudflare data center | `zone`, `account`, `colocation`, `host` | Counter |
| `cloudflare_zone_colocation_edge_response_bytes` | Response bytes per data center | `zone`, `account`, `colocation`, `host` | Counter |
| `cloudflare_zone_colocation_requests_total` | Requests per data center | `zone`, `account`, `colocation`, `host` | Counter |

### 3. Worker Metrics (4 metrics)

| Metric Name | Description | Labels | Type |
|-------------|-------------|---------|------|
| `cloudflare_worker_requests_count` | Total requests per worker script | `script_name`, `account` | Counter |
| `cloudflare_worker_errors_count` | Error count per worker script | `script_name`, `account` | Counter |
| `cloudflare_worker_cpu_time` | CPU time quantiles | `script_name`, `account`, `quantile` | Gauge |
| `cloudflare_worker_duration` | Duration quantiles (GB*s) | `script_name`, `account`, `quantile` | Gauge |

### 4. Load Balancer Metrics (2 metrics)

| Metric Name | Description | Labels | Type |
|-------------|-------------|---------|------|
| `cloudflare_zone_pool_health_status` | Pool health status (1=healthy, 0=unhealthy) | `zone`, `account`, `load_balancer_name`, `pool_name` | Gauge |
| `cloudflare_zone_pool_requests_total` | Requests per pool and origin | `zone`, `account`, `load_balancer_name`, `pool_name`, `origin_name` | Counter |

### 5. Security & Monitoring Metrics (4 metrics)

| Metric Name | Description | Labels | Type |
|-------------|-------------|---------|------|
| `cloudflare_zone_firewall_events_count` | Firewall events by action/source/rule/host/country | `zone`, `account`, `action`, `source`, `rule`, `host`, `country` | Counter |
| `cloudflare_zone_health_check_events_origin_count` | Health check events by status/IP/region/FQDN | `zone`, `account`, `health_status`, `origin_ip`, `region`, `fqdn` | Counter |
| `cloudflare_logpush_failed_jobs_account_count` | Failed logpush jobs at account level | `account`, `destination`, `job_id`, `final` | Counter |
| `cloudflare_logpush_failed_jobs_zone_count` | Failed logpush jobs at zone level | `destination`, `job_id`, `final` | Counter |

## 🔍 Data Flow Architecture

```mermaid
sequenceDiagram
    participant P as Prometheus
    participant E as Cloudflare Exporter
    participant CF as Cloudflare GraphQL API
    participant Z as Zones
    participant W as Workers
    participant LB as Load Balancers
    
    P->>E: Scrape /metrics
    E->>CF: Fetch Zone Analytics
    CF->>E: Zone Data
    E->>CF: Fetch Worker Analytics
    CF->>E: Worker Data
    E->>CF: Fetch Load Balancer Data
    CF->>E: Load Balancer Data
    E->>CF: Fetch Colocation Data
    CF->>E: Colocation Data
    E->>CF: Fetch Security Events
    CF->>E: Security Data
    E->>P: Return Prometheus Metrics
```

## 📈 Metrics Categories Breakdown

```mermaid
pie title Metrics Distribution by Category
    "Zone Analytics" : 20
    "Colocation Data" : 3
    "Worker Metrics" : 4
    "Load Balancer" : 2
    "Security & Monitoring" : 4
```

## 🚀 Features

### Core Functionality
- **Zone Analytics**: Comprehensive metrics for all Cloudflare zones including requests, bandwidth, threats, and performance data
- **Worker Metrics**: Cloudflare Workers analytics including CPU time, duration, errors, and request counts
- **Load Balancer Monitoring**: Health status and request distribution across load balancer pools and origins
- **Colocation Analytics**: Geographic distribution of traffic across Cloudflare's global network
- **Firewall Events**: Detailed firewall rule activity and threat detection metrics
- **Health Check Monitoring**: Origin health status and failure tracking
- **Logpush Job Monitoring**: Failed logpush job tracking for both account and zone levels
- **Free Tier Support**: Configurable to work with Cloudflare's free plan limitations

### Key Capabilities
- **Batch Processing**: Efficient API usage with configurable batch sizes (1-10 zones per request)
- **Flexible Zone Selection**: Include/exclude specific zones or scrape all zones
- **Rate Limiting**: Built-in protection against Cloudflare API rate limits
- **Multiple Authentication Methods**: Support for API tokens (recommended) and API key + email
- **Metrics Filtering**: Ability to exclude specific metrics via denylist
- **Health Endpoints**: Built-in health check endpoint at `/health`
- **Docker & Kubernetes Ready**: Containerized deployment with Helm chart support

## 🔧 Configuration

### Environment Variables

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `CF_API_TOKEN` | Cloudflare API token (recommended) | - | Yes* |
| `CF_API_EMAIL` | Cloudflare account email | - | Yes* |
| `CF_API_KEY` | Cloudflare API key | - | Yes* |
| `CF_ZONES` | Comma-separated list of zone IDs to export | All zones | No |
| `CF_EXCLUDE_ZONES` | Comma-separated list of zone IDs to exclude | None | No |
| `FREE_TIER` | Enable free tier mode (limits metrics) | `false` | No |
| `LISTEN` | Listen address and port | `:8080` | No |
| `METRICS_PATH` | Metrics endpoint path | `/metrics` | No |
| `SCRAPE_DELAY` | Scrape interval in seconds | `300` | No |
| `CF_BATCH_SIZE` | API request batch size (1-10) | `10` | No |
| `METRICS_DENYLIST` | Comma-separated list of metrics to exclude | None | No |

*Either `CF_API_TOKEN` OR both `CF_API_EMAIL` and `CF_API_KEY` are required.

### Command Line Flags

All environment variables can also be set via command line flags:

```bash
./cloudflare-exporter \
  --cf_api_token="your-token" \
  --cf_zones="zone1,zone2" \
  --listen=":8081" \
  --scrape_delay=300 \
  --free_tier=false
```

## 🔐 Authentication

### API Token (Recommended)
Create an API token in the Cloudflare dashboard with the following scopes:
- `Analytics:Read` - Required for zone-level metrics
- `Account.Account Analytics:Read` - Required for Worker metrics
- `Account Settings:Read` - Required for Worker metrics
- `Firewall Services:Read` - Required for firewall event metrics
- `Account.Account Rulesets:Read` - Required for account-level firewall rules

### API Key + Email (Legacy)
Use your Global API Key from the Cloudflare dashboard. **Note**: This provides full access to all Cloudflare resources.

## 🐳 Docker Deployment

### Quick Start
```bash
# Using API Token (recommended)
docker run -d \
  --name cloudflare-exporter \
  -p 8080:8080 \
  -e CF_API_TOKEN="your-api-token" \
  ghcr.io/lablabs/cloudflare_exporter:latest

# Using API Key + Email
docker run -d \
  --name cloudflare-exporter \
  -p 8080:8080 \
  -e CF_API_KEY="your-api-key" \
  -e CF_API_EMAIL="your-email@example.com" \
  ghcr.io/lablabs/cloudflare_exporter:latest
```

### Advanced Configuration
```bash
docker run -d \
  --name cloudflare-exporter \
  -p 8081:8081 \
  -e CF_API_TOKEN="your-api-token" \
  -e CF_ZONES="zone1,zone2,zone3" \
  -e LISTEN=":8081" \
  -e FREE_TIER="true" \
  -e SCRAPE_DELAY="600" \
  ghcr.io/lablabs/cloudflare_exporter:latest
```

## ☸️ Kubernetes Deployment

### Helm Chart
```bash
# Add the repository
helm repo add cloudflare-exporter https://lablabs.github.io/cloudflare-exporter/

# Install the exporter
helm install cloudflare-exporter cloudflare-exporter/cloudflare-exporter \
  --set cfApiToken="your-api-token" \
  --set cfZones="zone1,zone2"
```

### Example Values
```yaml
cfApiToken: "your-api-token"
cfZones: "zone1,zone2,zone3"
cfExcludeZones: "excluded-zone"
freeTier: false
scrapeDelay: 300
listen: ":8080"
metricsPath: "/metrics"
cfBatchSize: 10
```

## 📈 Grafana Dashboard

A comprehensive Grafana dashboard is available at:
**https://grafana.com/grafana/dashboards/13133**

![Dashboard Preview](https://i.ibb.co/HDsqDF1/cf-exporter.png)

## 🔍 Monitoring & Health Checks

### Health Endpoint
```
GET /health
```
Returns the health status of the exporter.

### Metrics Endpoint
```
GET /metrics
```
Returns all Prometheus metrics in the standard format.

### Example Prometheus Configuration
```yaml
scrape_configs:
  - job_name: 'cloudflare-exporter'
    static_configs:
      - targets: ['localhost:8080']
    metrics_path: '/metrics'
    scrape_interval: 60s
```

## 🚨 Free Tier Limitations

When `FREE_TIER=true` is set, the exporter will only scrape metrics available in Cloudflare's free plan:

```mermaid
graph LR
    A[Free Tier Mode] --> B[Basic Zone Metrics]
    A --> C[Worker Metrics]
    A --> D[Limited Analytics]
    
    E[Paid Plans] --> F[Full Zone Analytics]
    E --> G[Colocation Data]
    E --> H[Load Balancer Metrics]
    E --> I[Logpush Monitoring]
    E --> J[Detailed Security Events]
```

- Basic zone metrics (limited)
- Worker metrics (if available)
- No colocation data
- No detailed analytics
- No load balancer metrics
- No logpush monitoring

## 📊 GraphQL Data Sources

The exporter fetches data from Cloudflare's GraphQL Analytics API using these queries:

| Query Type | GraphQL Endpoint | Description |
|------------|------------------|-------------|
| Zone Analytics | `httpRequests1mGroups` | Comprehensive zone metrics |
| Firewall Events | `firewallEventsAdaptiveGroups` | Security events and rules |
| HTTP Details | `httpRequestsAdaptiveGroups` | Detailed request analytics |
| Health Checks | `healthCheckEventsAdaptiveGroups` | Origin health monitoring |
| Colocation | `httpRequestsAdaptiveGroups` | Geographic data distribution |
| Workers | `workersInvocationsAdaptive` | Worker performance metrics |
| Load Balancer | `loadBalancingRequestsAdaptiveGroups` | Load balancer analytics |
| Logpush | `logpushHealthAdaptiveGroups` | Logpush job health |

## 🤝 Contributing

We welcome contributions! Please see our [contributing guidelines](CONTRIBUTING.md) for details.

### Development Setup
```bash
# Clone the repository
git clone https://github.com/lablabs/cloudflare-exporter.git
cd cloudflare-exporter

# Build the binary
go build -o cloudflare-exporter .

# Run locally
./cloudflare-exporter --cf_api_token="your-token"
```

### Testing
```bash
# Run tests
go test ./...

# Run with specific zones
./cloudflare-exporter --cf_api_token="your-token" --cf_zones="zone1,zone2"
```


