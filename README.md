# GitHub Actions + Workload Identity Federation + Google Cloud Build

Demonstração prática de um pipeline de CI/CD entre GitHub Actions e Google
Cloud Build **sem armazenar chaves de conta de serviço** no repositório.

A autenticação usa OpenID Connect (OIDC) emitido pelo GitHub Actions,
validado pelo Google Cloud via Workload Identity Federation, que emite
credenciais temporárias apenas durante a execução do workflow.

## Componentes

- [`.github/actions/gcp-cloud-build`](.github/actions/gcp-cloud-build/action.yml) —
  Composite Action reutilizável que autentica via WIF, configura o `gcloud`
  e envia o build.
- [`.github/workflows/build.yml`](.github/workflows/build.yml) — workflow
  consumidor, disparado em push para `main`.
- [`cloudbuild.yaml`](cloudbuild.yaml) — build que constrói e publica uma
  imagem Docker no Artifact Registry.
- `Dockerfile` / `index.html` — aplicação de exemplo mínima.

## Arquitetura

```
GitHub Actions (OIDC token)
        -> GitHub OIDC Provider
        -> Google Cloud Workload Identity Provider
        -> Service Account (github-cloud-build@...)
        -> Cloud Build
        -> Artifact Registry
```

Nenhuma chave JSON é gerada ou armazenada como secret. A permissão
`id-token: write` no workflow autoriza apenas a emissão do token OIDC —
a autorização real acontece nas condições do Workload Identity Provider e
no binding IAM da service account.

Artigo completo com o passo a passo de implantação: [cloudforall.com.br/blog/github-actions-wif-cloud-build](https://cloudforall.com.br/blog/github-actions-wif-cloud-build/).
