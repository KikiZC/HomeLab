# Homelab

Personal and co-hosted server infrastructure for self-hosting services, communication, and experimentation.

## Topology

```
                        Internet
                            │
              ┌─────────────┴──────────────┐
              │                            │
     ┌────────▼────────┐         ┌─────────▼─────────┐
     │   Home Server   │         │  action-games.cz   │
     │    (personal)   │         │  (w/ @KarlBox28)   │
     └────────┬────────┘         └─────────┬──────────┘
              │                            │
     ┌────────▼────────┐         ┌─────────▼──────────┐
     │   jellyfin      │         │  nginx (rev. proxy) │
     │   llama.cpp     │         ├────────────────────┤
     │   docker        │         │  matrix + bridges  │
     │   nerva node    │         │  amp (game servers)│
     └─────────────────┘         │  grafana           │
                                 │  groupoffice (mail)│
                                 │  vikunja           │
                                 │  docker            │
                                 └────────────────────┘
```

## Services

```
┌── home server ────────────────────────────────────┐
│  jellyfin       personal media server             │
│  llama.cpp      local LLM inference (no cloud)    │
│  nerva node     cryptocurrency node / mining      │
│  docker         containerized services            │
└───────────────────────────────────────────────────┘

┌── action-games.cz ────────────────────────────────┐
│  nginx          reverse proxy + SSL (Let's Encrypt)│
│  matrix         synapse homeserver                │
│                 bridges: WhatsApp · Discord ·     │
│                          Instagram · Google Msgs  │
│                 federation with external servers  │
│  element web    matrix web client                 │
│  amp            game server panel (Minecraft+)    │
│  grafana        server performance monitoring     │
│  groupoffice    self-hosted mail server           │
│  vikunja        self-hosted task management       │
│  docker         multi-service orchestration       │
└───────────────────────────────────────────────────┘
```

co-hosted with [@KarlBox28](https://github.com/KarlBox28)

## What I learned

```
┌── skills gained ──────────────────────────────────┐
│  linux          server admin in production-like   │
│                 environment                       │
│  docker         compose, networking, volumes      │
│  nginx          reverse proxy, SSL termination    │
│  matrix         protocol, bridge config,          │
│                 federation setup                  │
│  grafana        dashboards, server monitoring     │
│  mail server    SPF, DKIM, DMARC                  │
│  networking     DNS, firewall, security           │
└───────────────────────────────────────────────────┘
```

Every service meant solving real problems —
DNS propagation, SSL certs, Docker networking,
or debugging why a Matrix bridge stopped syncing at 3am.
