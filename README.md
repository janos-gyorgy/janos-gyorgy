## Hi, I'm Janos

Platform engineer. I run a single-node k3s homelab as a hands-on environment for cloud-native tech — GitOps from the ground up, no managed services.

I like building things that make other things easier to understand: a self-updating knowledge system, an on/off switch for workloads, a brewing tracker that's exactly as complex as it needs to be.

---

### Projects

**[obsidian-brain-agent](https://github.com/janos-gyorgy/obsidian-brain-agent)** — AI pipeline that processes reading notes into a persistent second brain. Daily enrichment run, weekly epistemic analysis: concept topology, confidence calibration, staleness detection. Pure Python, stdlib only.

**[homelab-gitops-starter](https://github.com/janos-gyorgy/homelab-gitops-starter)** — Full single-node k3s cluster wired up with Argo CD, Traefik, Vault, External Secrets, Cilium, and Cloudflare tunnel. One `git push` deploys everything. Documented for rebuild from scratch.

**[gitops-argocd-umbrella-charts](https://github.com/janos-gyorgy/gitops-argocd-umbrella-charts)** — Helm charts that generate Applications, AppProjects, NetworkPolicies, and RBAC from a single `applications.yml`. The app-of-apps layer that drives the homelab.

**[homelab-split-ingress](https://github.com/janos-gyorgy/homelab-split-ingress)** — Zero open ports and valid local HTTPS at the same time: Cloudflare Tunnel for the outside, Pi-hole split DNS and a DNS-01 wildcard cert for the inside, one Traefik serving both.

**[brew-buddy](https://github.com/janos-gyorgy/brew-buddy)** — The brewing tracker. Recipes, batch lifecycle, pH/Brix fermentation logs, F2 variants. React + Hono + Drizzle + PostgreSQL, deployed with a Helm chart like everything else here.

**[dice-n-shrines-devlog](https://github.com/janos-gyorgy/dice-n-shrines-devlog)** — Design, math, and balance tuning for a browser strategy game ([playable](https://dice.hippotion.com)). Telemetry data found a balance problem playtesting never showed.

---

### Stack

`Kubernetes` `Argo CD` `Argo Workflows` `Helm` `Traefik` `Vault` `Cilium` `Python` `TypeScript`
