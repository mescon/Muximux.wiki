# Muximux Wiki

[![OWASP ASVS](https://img.shields.io/badge/OWASP_ASVS-Level_2-005571?logo=owasp)](security)
[![Security](https://sonarcloud.io/api/project_badges/measure?project=mescon_Muximux&metric=security_rating)](https://sonarcloud.io/summary/overall?id=mescon_Muximux)
[![Codecov](https://codecov.io/gh/mescon/Muximux/branch/main/graph/badge.svg)](https://codecov.io/gh/mescon/Muximux)
[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=mescon_Muximux&metric=alert_status)](https://sonarcloud.io/summary/overall?id=mescon_Muximux)

Muximux is a modern, self-hosted web application portal for your homelab. It runs as a single binary, serves on a single port, and stores all configuration in one YAML file. Add your self-hosted applications, organize them into groups, and access them from a unified dashboard with health monitoring, keyboard shortcuts, and a built-in reverse proxy.

![Muximux tour](https://raw.githubusercontent.com/mescon/Muximux/main/docs/muximux-tour.gif)

[![Muximux dashboard](https://raw.githubusercontent.com/mescon/Muximux/main/docs/screenshots/09-dashboard-dark.png)](https://raw.githubusercontent.com/mescon/Muximux/main/docs/screenshots/09-dashboard-dark.png)

## How You Can Use Muximux

Muximux is designed to fit your setup, from a simple dashboard to a full reverse proxy appliance.

**Dashboard only** -- Run Muximux behind your existing reverse proxy (Traefik, nginx, Caddy, etc.) with `auth: none` and let your proxy handle TLS and authentication. Apps open via their direct URLs or in iframes. This is the simplest setup.

**Dashboard + built-in reverse proxy** -- Same as above, but enable `proxy: true` on apps that don't work in iframes. Muximux proxies those apps through `/proxy/{slug}/`, stripping iframe-blocking headers and rewriting paths. This works in all deployment modes -- no extra configuration needed.

**Full reverse proxy appliance** -- Use Muximux as your only reverse proxy. Configure `tls.domain` for automatic HTTPS and declare your other services under `gateway_sites:` (or set them up in **Settings -> Gateway**) to serve them on their own subdomains. Caddy handles TLS certificates, HTTP-to-HTTPS redirects, and routing -- all from one binary. Optionally gate each subdomain behind the Muximux login (`require_auth: true`) so one sign-in covers your whole homelab. See [TLS & HTTPS](tls-and-gateway) and [Gateway Auth Gate](gateway-auth) for full walkthroughs.

## Table of Contents

- [Installation](installation) -- Docker, binary, and building from source
- [Getting Started](getting-started) -- First launch, onboarding wizard, and initial setup
- [Configuration Reference](configuration) -- Full config.yaml format and all available options
  - [Environment Variables](configuration#environment-variable-reference) -- every `MUXIMUX_*` variable, precedence, and the memory-only rule
- [Apps](apps) -- Adding, configuring, and managing applications
- [HTTP Actions](http-actions) -- Turn an app into a one-click HTTP request
- [Built-in Reverse Proxy](reverse-proxy) -- Proxying app traffic through Muximux
- [Docker Discovery](docker-discovery) -- Auto-import containers as apps with a background refresh poller
  - [Label reference](docker-discovery#full-label-reference) -- every `muximux.app.*`, `muximux.group.*` and `muximux.gateway.*` label
  - [Group labels](docker-discovery#group-labels) -- icon, colour and order for Docker-created groups
  - [Docker Swarm and Compose](docker-discovery#docker-swarm-and-compose) -- stable tracking keys, service labels and published ports
  - [Upgrading to 3.6](docker-discovery#upgrading-to-36) -- what changes on the first refresh after an upgrade
- [Security Overview](security) -- Security measures, OWASP ASVS compliance, and hardening details
- [Authentication](authentication) -- Built-in auth, forward auth, and OIDC
  - [OIDC from environment variables](authentication#configuring-oidc-with-environment-variables) -- single sign-on with no `config.yaml`, secrets from Docker secrets
  - [Microsoft Entra ID](oidc-microsoft-entra-id) -- step-by-step OIDC setup, including readable group names
  - [Keycloak](oidc-keycloak) -- realm-based OIDC client with the `groups` mapper
  - [Authentik](oidc-authentik) -- OAuth2 / OpenID provider with the `groups` scope
  - [Pocket ID](oidc-pocket-id) -- minimal self-hosted IdP with passkey sign-in
  - [Zitadel](oidc-zitadel) -- self-hosted IdP with project roles as groups
  - [Google](oidc-google) -- consumer + Workspace accounts (no group support)
  - [Authelia](forward-auth-authelia) -- forward auth via Traefik / Nginx / Caddy, or OIDC mode
  - [Cloudflare Access](forward-auth-cloudflare-access) -- forward auth via Cloudflare Zero Trust
- [TLS & HTTPS](tls-and-gateway) -- Automatic certificates, custom certificates, and gateway mode
- [Gateway Examples](gateway-examples) -- Recipes for proxying common homelab services
- [Gateway Auth Gate](gateway-auth) -- Single sign-on across gateway subdomains
- [Navigation & Layout](navigation) -- Sidebar positions, auto-hide, labels, and display options
- [Split View](split-view) -- Side-by-side or stacked app panels with draggable divider
- [Themes](themes) -- Built-in themes, custom themes, and CSS custom properties (all bundled themes meet WCAG AA contrast)
- [Health Monitoring](health-monitoring) -- Opt-in health checks and status indicators
- [Keyboard Shortcuts](keyboard-shortcuts) -- Default shortcuts and custom keybindings
  - [Keyboard navigation and accessibility](keyboard-shortcuts#keyboard-navigation) -- focus, dialogs, screen readers and reduced motion
- [Icons](icons) -- Dashboard Icons, Lucide icons, custom icons, and caching
- [Translations](translations) -- Interface languages and contributing a translation
- [Deployment Guide](deployment) -- Production deployment, reverse proxies, and networking
- [Troubleshooting](troubleshooting) -- Common issues and solutions, including [upgrading to 3.6](troubleshooting#upgrading-to-36)
- [Debug Logging](debug-logging) -- Backend and frontend debug output
- [API Reference](api) -- REST API endpoints for programmatic access
