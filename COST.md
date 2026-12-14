# COST.md: churn-api on Azure (monthly estimate)

Prices: Azure retail pay-as-you-go, USD, region **East US**, 730 hours/month, checked Dec 2026.
Rows marked *verify* should be confirmed in the Azure pricing calculator.

## Option A: AKS (same setup as the minikube lab)

| Item | Assumption | $/month |
|---|---|---|
| AKS control plane, Free tier | no SLA, fine for < 10 nodes | 0.00 |
| 2 x Standard_B2s nodes (2 vCPU, 4 GiB) | $0.0416/h each, Linux | 60.74 |
| OS disks | 2 x 32 GiB Standard SSD (*verify*) | ~5.00 |
| Standard Load Balancer | first 5 rules ~$0.025/h (*verify*) | ~18.25 |
| Public IP (Standard) | ~$0.005/h (*verify*) | ~3.65 |
| Monitoring | kube-prometheus-stack runs on the same nodes | 0.00 |
| **Total (Free tier)** | | **~87.6** |
| + Standard tier (uptime SLA) | $0.10/h per cluster | +73.00 → **~160.6** |

UAE North (closest region to Jordan) is about 20% more for the nodes (B2s ~$0.050/h).

## Option B: Azure Container Apps (Consumption, scale to zero)

Free every month: 180,000 vCPU-s, 360,000 GiB-s, 2 M requests.
Active price: $0.000024 per vCPU-s, $0.000003 per GiB-s.

| Scenario | Usage | $/month |
|---|---|---|
| Class/demo traffic | 1 replica (0.5 vCPU, 1 GiB), active ~2 h/day → 108,000 vCPU-s, 216,000 GiB-s | **0.00** (inside free grant) |
| Always on | 1 replica 24/7 → 1,296,000 vCPU-s, 2,592,000 GiB-s, minus free grant | **~33.5** |

## When each choice wins

Container Apps wins for low or bursty traffic like this course project: it scales to zero, so an idle API costs almost nothing, and there are no nodes to patch.
AKS wins when traffic is steady and high, or when we need the full Kubernetes toolbox we used in this lab (Argo CD, custom HPA metrics, Prometheus, several services sharing the same nodes), because a fixed node bill becomes cheaper per request.
The break-even point is roughly when the API is busy most of the day: one always-on Container App (~$34) is still cheaper than the AKS cluster (~$88), so AKS only pays off with more replicas or several services on the same nodes.
