# The Reverse Proxy Shift: Why Engineers Are Moving from NGINX to Traefik and Caddy


**Tags:** NGINX, Traefik, Caddy, DevOps, Kubernetes, Cloud Infrastructure, Reverse Proxy

---

## Introduction

NGINX has been the default reverse proxy for over a decade. It is battle-tested, performant, and runs on a huge percentage of the internet. But in 2026, a growing number of DevOps engineers and platform teams are quietly replacing it — or at least stopping reaching for it by default.

The shift is not because NGINX is broken. It is because the infrastructure landscape has changed. Containers, Kubernetes, dynamic service discovery, and automatic SSL have become the norm. NGINX was designed for a world of static config files and manual reloads. Traefik and Caddy were designed for the world we actually live in now.

This article breaks down why the shift is happening, what Traefik and Caddy bring to the table, and how to decide which one belongs in your stack.

---

## What NGINX Does Well (And Why It Is Still Everywhere)

NGINX is not going anywhere overnight. It still powers a massive portion of production infrastructure for good reasons:

- **Raw performance.** NGINX's event-driven, non-blocking architecture handles high concurrency with minimal memory.
- **Maturity.** It has been in production for 20+ years. The edge cases are known, the documentation is extensive, and the community is enormous.
- **Flexibility.** NGINX can serve static files, act as a reverse proxy, terminate SSL, do load balancing, and function as an API gateway — all in one tool.
- **Ecosystem.** NGINX Plus, NGINX Ingress Controller for Kubernetes, and deep integration with most cloud platforms.

So why are people moving away from it?

---

## The Problem with NGINX in Modern Infrastructure

### Static Configuration in a Dynamic World

NGINX config is file-based. Every change — adding a new upstream, updating a route, rotating a certificate — requires editing a file and reloading the process. In a Kubernetes environment where services spin up and down constantly, this becomes a serious operational burden.

You end up writing automation just to manage your proxy config. That is complexity on top of complexity.

### SSL Certificate Management is Manual

NGINX does not handle SSL certificates natively. You need Certbot, cron jobs for renewal, and careful coordination to avoid downtime during rotation. It works, but it is glue code you have to maintain.

### No Native Service Discovery

NGINX has no awareness of your container orchestration layer. It does not know when a new pod comes up in Kubernetes or when a container restarts with a new IP. You need the NGINX Ingress Controller, custom scripts, or a service mesh to bridge that gap.

### Configuration Complexity

A production NGINX config for a multi-service application can run to hundreds of lines. SSL settings, upstream blocks, location blocks, proxy headers, rate limiting, gzip — it is verbose, and mistakes are easy to make and hard to spot.

---

## Traefik: Built for Containers and Kubernetes

Traefik was built from the ground up for dynamic, containerised environments. It is the reverse proxy that actually understands Docker and Kubernetes natively.

### How Traefik Works

Instead of reading static config files, Traefik watches your infrastructure directly. It connects to Docker, Kubernetes, Consul, or other providers and automatically discovers services as they come and go. When you deploy a new container, Traefik picks it up and starts routing to it — no config change, no reload.

```yaml
# docker-compose.yml — Traefik picks this up automatically
services:
  myapp:
    image: myapp:latest
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.myapp.rule=Host(`myapp.example.com`)"
      - "traefik.http.routers.myapp.entrypoints=websecure"
      - "traefik.http.routers.myapp.tls.certresolver=letsencrypt"
```

That is it. No separate nginx.conf. No certbot cron job. Traefik reads the labels, creates the route, and provisions the SSL certificate automatically.

### Automatic SSL with Let's Encrypt

Traefik has built-in ACME support. Point it at Let's Encrypt, add `tls.certresolver` to your service labels, and certificates are provisioned and renewed automatically.

```yaml
# traefik.yml
certificatesResolvers:
  letsencrypt:
    acme:
      email: your@email.com
      storage: /letsencrypt/acme.json
      httpChallenge:
        entryPoint: web
```

### Kubernetes-Native with IngressRoute

In Kubernetes, Traefik provides its own CRD that is more expressive than the standard Ingress spec:

```yaml
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: myapp-route
spec:
  entryPoints:
    - websecure
  routes:
    - match: Host(`myapp.example.com`)
      kind: Rule
      services:
        - name: myapp-svc
          port: 80
  tls:
    certResolver: letsencrypt
```

### Middleware: Composable Request Handling

Traefik's middleware system lets you compose request handling logic as reusable components:

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: rate-limit
spec:
  rateLimit:
    average: 100
    burst: 50
```

### Built-in Dashboard and Observability

Traefik ships with a real-time dashboard showing all your routes, services, and middleware. It also exposes Prometheus metrics out of the box — no plugins, no extra config.

---

## Caddy: Simplicity and Automatic HTTPS by Default

If Traefik is the Kubernetes-native choice, Caddy is the "it just works" choice. Caddy's entire philosophy is that HTTPS should be automatic and configuration should be human-readable.

### The Caddyfile

Caddy's config format is remarkably clean:

```
myapp.example.com {
    reverse_proxy localhost:3000
}
```

That is a complete, production-ready reverse proxy config with automatic HTTPS. Caddy handles the Let's Encrypt certificate, the HTTP-to-HTTPS redirect, and TLS configuration automatically. No Certbot. No cron jobs. No separate SSL block.

Compare that to the equivalent NGINX config which requires a separate server block for HTTP redirect, SSL certificate paths, TLS protocol configuration, and all proxy headers — easily 25+ lines for what Caddy does in 3.

### Automatic HTTPS — Not Optional, Not a Plugin

Caddy treats HTTPS as the default, not an add-on. When you specify a domain, Caddy automatically obtains a certificate from Let's Encrypt, configures TLS with modern secure defaults, redirects HTTP to HTTPS, and renews the certificate before it expires. You configure none of this. It just happens.

### The JSON API

Beyond the Caddyfile, Caddy exposes a full REST API for dynamic configuration:

```bash
curl -X POST http://localhost:2019/config/apps/http/servers/srv0/routes \
  -H "Content-Type: application/json" \
  -d '{
    "match": [{"host": ["newservice.example.com"]}],
    "handle": [{"handler": "reverse_proxy", "upstreams": [{"dial": "localhost:4000"}]}]
  }'
```

Changes apply instantly and atomically — no reload, no downtime.

### Docker Integration

Caddy works well with Docker using the `caddy-docker-proxy` plugin:

```yaml
services:
  caddy:
    image: lucaslorentz/caddy-docker-proxy:latest
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock

  myapp:
    image: myapp:latest
    labels:
      caddy: myapp.example.com
      caddy.reverse_proxy: "{{upstreams 3000}}"
```

---

## Head-to-Head Comparison

| Feature | NGINX | Traefik | Caddy |
|---|---|---|---|
| Automatic HTTPS | No (needs Certbot) | Yes | Yes (default) |
| Service discovery | No | Yes (Docker, K8s, Consul) | Via plugin |
| Config format | nginx.conf | YAML / Labels / CRDs | Caddyfile / JSON |
| Config reload | Manual | Automatic | Automatic / API |
| Kubernetes native | Via Ingress Controller | Yes (IngressRoute CRD) | Basic |
| Built-in dashboard | No | Yes | No |
| Prometheus metrics | Via stub_status | Built-in | Via plugin |
| Performance | Excellent | Good | Good |
| Learning curve | Medium | High | Low |
| Best for | High-traffic, static infra | Kubernetes, microservices | Simplicity, small-medium |

---

## When to Use Each One

**Stick with NGINX if:**
- You are running high-traffic, static infrastructure where raw performance is the priority
- Your team already has deep NGINX expertise and established tooling
- You need fine-grained control over every aspect of request handling

**Choose Traefik if:**
- You are running Kubernetes or Docker with many services
- You want zero-touch SSL and automatic service discovery
- You need a built-in dashboard and Prometheus metrics without extra setup
- Your services change frequently and you cannot afford manual config updates

**Choose Caddy if:**
- You want the simplest possible path to HTTPS in production
- You are running a small to medium deployment where simplicity matters
- You want automatic certificate management without any external tooling

---

## Real-World Migration: NGINX to Traefik on Kubernetes

You start with an NGINX Ingress that still needs cert-manager as a separate component:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  tls:
    - hosts:
        - myapp.example.com
      secretName: myapp-tls
  rules:
    - host: myapp.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: myapp-svc
                port:
                  number: 80
```

With Traefik's IngressRoute, cert-manager is no longer needed — Traefik handles it directly:

```yaml
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: myapp-route
spec:
  entryPoints:
    - websecure
  routes:
    - match: Host(`myapp.example.com`)
      kind: Rule
      services:
        - name: myapp-svc
          port: 80
  tls:
    certResolver: letsencrypt
```

One less component to manage. One less thing to break.

---

## Real-World Migration: NGINX to Caddy on a VPS

Your entire NGINX + Certbot setup — config files, cron jobs, renewal hooks — gets replaced with a single Caddyfile:

```
myapp.example.com {
    reverse_proxy localhost:3000
}

api.example.com {
    reverse_proxy localhost:4000
}
```

Caddy handles both domains, both certificates, both renewals. Automatically.

---

## Is NGINX Actually Dying?

Not dying — but its dominance is eroding in specific contexts. NGINX still makes sense for high-performance, static infrastructure where you need maximum control. But for the majority of modern cloud-native workloads — containerised apps, Kubernetes deployments, microservices — it is no longer the obvious default.

The trend is clear: teams building new infrastructure in 2026 are increasingly reaching for Traefik or Caddy first, and only falling back to NGINX when they have a specific reason to.

---

## Conclusion

NGINX built the modern web. But modern infrastructure has moved on — dynamic service discovery, automatic SSL, and container-native routing are now table stakes, not nice-to-haves.

Traefik solves the Kubernetes and microservices problem elegantly. Caddy solves the simplicity and automatic HTTPS problem better than anything else. Both are production-ready, actively maintained, and used at scale.

If you are starting a new project today, the question is not "should I use NGINX?" — it is "do I need Traefik's dynamic routing or Caddy's simplicity?"

---

## Resources

- [Traefik Documentation](https://doc.traefik.io/traefik/)
- [Caddy Documentation](https://caddyserver.com/docs/)
- [NGINX Documentation](https://nginx.org/en/docs/)
- [Traefik GitHub](https://github.com/traefik/traefik)
- [Caddy GitHub](https://github.com/caddyserver/caddy)
