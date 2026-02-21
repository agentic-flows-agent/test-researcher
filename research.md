# Cloudflare Containers Research Summary

## What Are Cloudflare Containers?

Cloudflare Containers is a serverless container platform that allows developers to run containerized applications (Docker images) globally across Cloudflare's network of 320+ cities. Announced in April 2025 and released in public beta in June 2025, Containers run on the Workers Paid plan ($5/month) and extend the capabilities of Cloudflare Workers.

Containers let you deploy code written in **any programming language**, built for any runtime, as part of apps built on Workers. They're designed for workloads that exceed what Workers can handle, such as:
- Existing applications distributed as container images
- Applications requiring a full Linux environment or specific runtimes
- Resource-intensive applications needing multiple CPU cores, large amounts of memory, or disk space

## How Containers Differ from Workers

| Feature | Cloudflare Workers | Cloudflare Containers |
|---------|-------------------|---------------------|
| **Languages** | JavaScript, TypeScript, Rust, Python, Go | Any language/runtime (Docker) |
| **Execution Model** | Stateless, event-driven functions | Stateful container instances |
| **Resources** | Up to 128MB memory, 50ms CPU | Up to several GB memory, multiple CPU cores |
| **Filesystem** | Ephemeral | Full Linux filesystem |
| **Deployment** | Simple function code | Container images |
| **Cold Start** | ~5-15ms | ~13 seconds |
| **Pricing** | Per request/GB-hr | Per vCPU-second, GiB-second, GB-second |

Workers are ideal for lightweight, stateless tasks. Containers complement Workers by enabling heavier workloads while maintaining Cloudflare's serverless, globally distributed architecture.

## Pricing

Containers are available on the **Workers Paid plan** ($5/month) and bill for actual resource consumption:

| Resource | Free (Monthly) | Paid Plan Overage |
|----------|---------------|-------------------|
| **Memory** | 25 GiB-hours | $0.0000025 per GiB-second |
| **CPU** | 375 vCPU-minutes | $0.000020 per vCPU-second |
| **Disk** | 200 GB-hours | $0.00000007 per GB-second |

Billing starts when a request is sent to a container or when manually started, and stops when the container goes to sleep (after a timeout). This enables **scale-to-zero** pricing—only pay for what you use.

## Key Takeaways

- Cloudflare Containers extend Workers to support heavier, stateful workloads
- They run Docker images globally with no Kubernetes or regional configuration
- Containers are orchestrated via Workers code, not YAML
- Pricing is competitive vs. AWS Fargate, Google Cloud Run, and Azure Container Apps
- Trade-off: ~13s cold starts vs. traditional serverless, but global edge deployment

## Sources

- [Cloudflare Containers Documentation](https://developers.cloudflare.com/containers/)
- [Cloudflare Containers Pricing](https://developers.cloudflare.com/containers/pricing/)
- [Cloudflare Blog: Containers Coming in June 2025](https://blog.cloudflare.com/cloudflare-containers-coming-2025/)
- [Workers & Pages Pricing](https://www.cloudflare.com/plans/developer-platform-pricing/)
