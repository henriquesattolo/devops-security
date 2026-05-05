# devops-security

🛡️ **DevSecOps** — segurança integrada ao pipeline: SAST, DAST, scan de containers, gerenciamento de segredos.

> Pipeline de segurança que pode ser **plugado em qualquer um dos seus repos atuais** (devops-testing, devops-helm, etc).

## Stack

| Camada | Ferramenta | O que faz |
|---|---|---|
| SAST (código) | **Semgrep** | Encontra padrões inseguros no código fonte |
| Dependências | **Trivy** + Dependabot | Vulnerabilidades em libs Python/JS |
| Container | **Trivy** + **Grype** | CVEs na imagem Docker |
| Segredos | **Gitleaks** | Detecta API keys vazadas em commits |
| IaC | **Checkov** + **tfsec** | Misconfigurations em Terraform/K8s |
| DAST | **OWASP ZAP** | Pen-test automatizado da app rodando |

## Estrutura

```
devops-security/
├── .github/workflows/
│   ├── sast.yml                # Semgrep em todo PR
│   ├── secrets-scan.yml        # Gitleaks
│   ├── container-scan.yml      # Trivy na imagem buildada
│   ├── iac-scan.yml            # Checkov/tfsec em terraform/
│   └── dast-nightly.yml        # OWASP ZAP toda noite
├── policies/
│   ├── semgrep/                # regras customizadas
│   └── opa/                    # políticas Open Policy Agent
├── scripts/
│   ├── pre-commit-secrets.sh
│   └── trivy-image.sh
└── docs/
    ├── threat-model.md
    └── incident-runbook.md
```

## Diferenciais

- ✅ **Shift-left** — segurança roda em **todo PR**, não só em produção
- ✅ **Quebra o build** se vulnerabilidade crítica
- ✅ **SBOM** gerado automaticamente (CycloneDX)
- ✅ **Pre-commit hooks** locais (gitleaks + trivy)
- ✅ **Threat modeling** documentado em Markdown
- ✅ **Runbook de incidente** pronto (vazamento de secret, container comprometido)

## Como integrar nos seus outros repos

Cada workflow é um arquivo `.yml` autocontido. Para adicionar SAST ao `devops-testing`:

```bash
# No repo devops-testing:
mkdir -p .github/workflows
cp <devops-security>/.github/workflows/sast.yml .github/workflows/
git add . && git commit -m "feat: add SAST scan"
```

## Roadmap

- [ ] Integração com **GitHub Advanced Security**
- [ ] Dashboard consolidado (DefectDojo)
- [ ] **HashiCorp Vault** local para secrets
- [ ] Política de **assinatura de imagens** com Cosign

## Autor

**Henrique Sattolo** — [github.com/henriquesattolo](https://github.com/henriquesattolo)
