# DevOps Launchpad — React application

A React + Vite learning workspace for the existing DevOps Learning Journey repository. This is an additive migration: the original HTML/CSS/JavaScript site, study pages, Dockerfile, Compose configuration, Jenkinsfile and Kubernetes resources remain in the repository.

## Run locally

```bash
cd react-app
npm install
npm run dev
```

Production build:

```bash
npm run build
npm run preview
```

## Included

- Responsive learning dashboard and navigation
- Structured roadmap: Linux, networking, Git, Bash, Python, Docker, CI/CD, cloud, Terraform, Ansible, Kubernetes, Helm, GitOps, monitoring, SRE and DevSecOps
- Trusted official documentation links for each learning track
- Browser-local topic progress tracking
- Hands-on project briefs with practical acceptance evidence
- Career roles, portfolio checklist and interview preparation topics
- DevOps glossary and roadmap search

## Suggested learning workflow

1. Study one topic and take notes in your own words.
2. Complete a small terminal lab.
3. Commit scripts, manifests and documentation to Git.
4. Build a project that combines multiple tools.
5. Add screenshots, architecture diagrams and troubleshooting notes.
6. Explain the design decisions and failure recovery in your README.

## DevOps delivery path

Git → GitHub pull request → automated checks → Docker build → Trivy scan → image registry → Kubernetes deployment → Prometheus metrics → Grafana dashboards and alerts.

## Important

Progress is stored in this browser using localStorage; it is not synchronized between devices or users. Do not place credentials, access tokens, passwords or production secrets in this frontend. The frontend is static and must not contain private API keys.

## Existing project preservation

The React app lives in `react-app/` so the original website and its deployment files are not deleted or overwritten. Review and migrate legacy pages incrementally after validating their content and asset paths.