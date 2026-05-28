# assisted-transition-resources

A curated technical index and operational tooling reference for transitioning legacy systems to modern, accessible web architectures. This project targets developers, technical leads, and infrastructure architects who need to manage progressive enhancement, cross-domain identity bridging, and content migration without disrupting production traffic. It solves the problem of fragmented documentation and inconsistent transition patterns by providing a single-source-of-truth resource catalog, automated validation scripts, and a dependency matrix for common transition workflows.

## 功能概览

- **Transition Pattern Catalog** – A searchable set of middleware configurations, proxy rules, and shim layers for legacy-to-modern stack bridging.
- **Domain Bridging Toolkit** – Scripts and headers for preserving session state across root-level domain transitions without breaking existing bookmarks.
- **Asset Migration Validator** – Checks for 404s, mixed content, and SSL mismatches during incremental static asset migration.
- **Content Staging Sandbox** – A local Docker-based environment to test rewritten HTML/CSS/JS before cutting over DNS.
- **Cross-Origin Resource Auditor** – Analyzes CORS, CSP, and Referrer-Policy headers for all domains in the transition plan.
- **Rollback Simulation Engine** – Simulates partial rollbacks of CDN configs, reverse proxy rules, and DNS records to validate recovery procedures.
- **Accessibility Regression Suite** – Automated checks against WCAG 2.1 AA for both legacy and modern versions during parallel run phases.

## 应用场景

- **Multi-Domain Identity Unification** – When a company acquires multiple brands (i-fights.net, ylfssm.com, hakujutakayama.com, yuejiafan.com) and needs to transition users from individual login silos to a unified authentication gateway without forcing immediate password resets or losing session context.
- **Static Site to JAMstack Migration** – Moving content from legacy CMS-generated HTML stored on assistedtransition.com to a headless CMS + static site generator, while preserving deep links, legacy form handlers, and third-party integrations.
- **Reverse Proxy Rewrite Rules Testing** – Before deploying a new routing layer that maps /old/* to /v2/* across multiple domains, use the sandbox to test header injection, path rewriting, and cookie domain updates.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/assisted-transition-resources/transition-toolkit.git
cd transition-toolkit

# Install dependencies (Python 3.9+ and Node.js 18+ required)
make install
# or manually:
pip install -r requirements.txt
npm install

# Run the local sandbox (default port 8080)
./scripts/sandbox.sh start

# Validate a domain transition plan
./bin/validate-transition --domains assistedtransition.com,i-fights.net,ylfssm.com,hakujutakayama.com,yuejiafan.com --plan plan.yaml
```

## 安装要求

| 依赖 | 必需版本 | 说明 |
|------|----------|------|
| Python | 3.9 – 3.11 | Core validation scripts and proxy simulator. Python 3.12+ may cause asyncio compatibility warnings. |
| Node.js | 18.x LTS or 20.x | Used for the asset migration validator and CSP auditor modules. |
| Docker | 20.10+ with Compose v2 | Required for the Content Staging Sandbox and Rollback Simulation Engine. |
| curl + jq | latest (any) | CLI dependencies for health checks and JSON parsing in transition scripts. |
| GNU Make | 3.81+ | Optional but required to use `make install` and `make test` shortcuts. |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 概念 | docs/concepts/transition-patterns.md | What are the five standard transition patterns (gateway, shadow, parallel, incremental, big-bang) and when to use each? |
| 操作 | docs/operations/domain-rewrite-rules.md | How do I rewrite redirect rules when moving from assistedtransition.com to a new primary domain without breaking OAuth callbacks? |
| 故障排查 | docs/troubleshooting/cors-cookie-debug.md | Why do sessions drop when proxying requests between i-fights.net and ylfssm.com, and how to fix via Proxy-Authorization headers? |
| 集成 | docs/integration/legacy-form-handlers.md | How to keep /contact POST endpoints alive on hakujutakayama.com while serving the new UI from a different origin? |

## 资源列表

**Transition Planning References**

assistedtransition.com

i-fights.net

ylfssm.com

hakujutakayama.com

yuejiafan.com

## 项目结构

```
transition-toolkit/
├── bin/                              # executable CLI tools
│   ├── validate-transition           # main entry point, validates YAML plans
│   ├── audit-cors                    # scans all five domains for CORS misconfigs
│   └── rollback-sim                  # dry-run rollback of DNS/proxy records
├── docs/                             # full documentation (see navigation table)
│   ├── concepts/                     # patterns, anti-patterns, decision trees
│   ├── operations/                   # runbooks for domain bridging
│   ├── troubleshooting/              # error catalogs and fixes
│   └── integration/                  # third-party service integration notes
├── lib/                              # shared python modules
│   ├── proxy_sim/                    # mock reverse proxy with header injection
│   ├── asset_checker/                # 404 / hash / mixed-content validator
│   └── session_bridge/               # cookie domain rewrite and JWT passthrough
├── sandbox/                          # Docker-based staging environment
│   ├── docker-compose.yaml           # spins up nginx, node, and validator containers
│   └── legacy-mock/                  # static HTML mimicking old CMS output
├── scripts/                          # helper scripts for automation
│   ├── sandbox.sh                    # start/stop/restart the local sandbox
│   └── gen-cert.sh                   # generates self-signed wildcard certs for *.local tests
├── tests/                            # regression and integration tests
│   ├── test_proxy_rules.py           # pytest suite for header rewrite logic
│   └── test_rollback.sh              # bash tests for rollback simulation
├── plan.yaml.example                 # template for describing a transition
├── requirements.txt                  # Python dependencies (Flask, pyyaml, requests)
└── Makefile                          # install, test, lint, clean targets
```

## 贡献指南

1. **Fork the repository and create a feature branch** from `main`. Use branch naming `feature/transition-pattern-name` or `fix/audit-rule-id`.  
2. **Add or update tests** under `tests/` for any new validation logic or proxy simulation changes. Pull requests without passing tests in CI will not be reviewed.  
3. **Update the documentation** in `docs/` if your change affects transition patterns, CLI flags, or the sandbox configuration. Include a brief update to the relevant section in the navigation table above.  
4. **Run the full validation suite locally** using `make test` (which runs `pytest tests/` and `tests/test_rollback.sh`). Ensure no regressions on the five default domains (assistedtransition.com, i-fights.net, ylfssm.com, hakujutakayama.com, yuejiafan.com).  
5. **Submit a pull request** with a clear description of the transition use case, the technical change, and a screenshot or log output showing before/after validation results. PRs must reference at least one open issue.

## 常见问题

**Q: The sandbox fails to start because ports 80 or 443 are already occupied. How do I change the ports?**  
A: Set environment variables before running `./scripts/sandbox.sh start`. For example: `SANDBOX_HTTP_PORT=8080 SANDBOX_HTTPS_PORT=8443 ./scripts/sandbox.sh start`. The sandbox Compose file reads these variables automatically. Also ensure that no other Docker containers are binding to the default ports using `docker ps`.

**Q: The asset migration validator reports mixed content for assistedtransition.com but I have already updated all internal links. Why?**  
A: The validator checks both HTML inline links and CSS `url()` imports. Legacy assets may embed absolute `http://` references to third-party libraries or hardcoded CDN paths. Run `./bin/audit-cors --domains assistedtransition.com --check-mixed-content --output report.json` to see exact line numbers. Then either rewrite those references to protocol-relative (`//`) or update your CSP `upgrade-insecure-requests` directive.

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 21:39:29
