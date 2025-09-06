# Cinnamon Load Shedder - Kubernetes Deployment

This directory contains Kubernetes manifests for deploying Uber's Cinnamon load shedder, a sophisticated load balancing and request prioritization system based on century-old algorithms (TCP Vegas and PID controllers).

## Architecture Overview

Cinnamon is a load-shedding library that provides:
- Dynamic capacity adjustment using modified TCP Vegas algorithm
- Request prioritization with 6 tiers and 128 cohort buckets (768 total priority levels)
- PID controller-based load adjustment
- Minimal latency overhead (1ms average)
- Integration with Jaeger for request tracing and priority propagation

## Files Description

- `deployment.yaml` - Main application deployment with 3 replicas
- `service.yaml` - Service definitions (regular and headless)
- `configmap.yaml` - Configuration for Cinnamon parameters
- `serviceaccount.yaml` - RBAC configuration
- `servicemonitor.yaml` - Prometheus metrics collection
- `hpa.yaml` - Horizontal Pod Autoscaler for dynamic scaling
- `networkpolicy.yaml` - Network security policies
- `kustomization.yaml` - Kustomize configuration for easy deployment

## Key Features

### Load Shedding Algorithm
- **TCP Vegas**: Century-old congestion control algorithm adapted for load shedding
- **PID Controller**: 17th-century control theory for dynamic adjustment
- **Priority System**: 6-tier system with 128 user cohort buckets

### Priority Tiers (0=highest, 5=lowest)
- Tier 0: VIP users (99% acceptance)
- Tier 1: Premium users (95% acceptance)  
- Tier 2: Regular users (90% acceptance)
- Tier 3: Basic users (80% acceptance)
- Tier 4: Limited users (60% acceptance)
- Tier 5: Background/batch (30% acceptance)

### Monitoring & Observability
- Prometheus metrics on port 8081
- Jaeger tracing integration
- Health checks at `/health` and `/ready`

## Deployment

### Prerequisites
- Kubernetes cluster with RBAC enabled
- Prometheus Operator (for ServiceMonitor)
- Jaeger deployment for tracing

### Deploy with kubectl
```bash
kubectl apply -f .
```

### Deploy with Kustomize
```bash
kubectl apply -k .
```

## Configuration

The main configuration is in `configmap.yaml`. Key parameters:

- **TCP Vegas parameters**: alpha=2, beta=4, gamma=1
- **PID Controller**: P=0.1, I=0.01, D=0.001, setpoint=0.8
- **Rate limits**: 10k RPS with 1k burst
- **Priority thresholds**: Configurable per tier

## Scaling

The HPA is configured to:
- Scale between 3-20 replicas
- Target 70% CPU and 80% memory utilization
- Custom metric: 100 requests/second per pod
- Conservative scale-down (5 minute window)

## Security

- Non-root container execution
- Read-only root filesystem
- Network policies for ingress/egress control
- Service account with minimal RBAC permissions

## Monitoring

Access metrics at: `http://service:8081/metrics`

Key metrics include:
- `cinnamon_requests_total` - Total requests by priority
- `cinnamon_requests_rejected` - Rejected requests by tier
- `cinnamon_latency_histogram` - Request latency distribution
- `cinnamon_capacity_utilization` - Current capacity utilization

## Troubleshooting

Check pod status:
```bash
kubectl get pods -l app=cinnamon-load-shedder
```

View logs:
```bash
kubectl logs -l app=cinnamon-load-shedder --tail=100
```

Check configuration:
```bash
kubectl get configmap cinnamon-config -o yaml
```