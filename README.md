# fe-beta

Frontend di test per il flusso GitOps con [doco-cd](https://doco.cd).

Ad ogni push su `main` la CI:
1. builda e pusha `ghcr.io/<owner>/fe-beta:<sha>`;
2. fa commit del nuovo tag in `deploy/fe-beta/compose.yaml` nel **repo GitOps**. È doco-cd a fare il deploy, leggendo quel repo.

Questo repo non contiene nulla di doco-cd: sa solo come buildarsi e quale file aggiornare nel repo GitOps.

## Configurazione (Settings → Secrets and variables → Actions)

| Tipo | Nome | Valore |
|---|---|---|
| Variable | `GITOPS_REPO` | `<owner>/<repo-gitops>` |
| Secret | `GITOPS_TOKEN` | fine-grained PAT con *Contents: Read and write* sul solo repo GitOps |
