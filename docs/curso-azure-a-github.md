# Curso "DevSecOps with Azure DevOps" adaptado a GitHub Actions

| Sección del curso | Azure DevOps | GitHub |
|---|---|---|
| 3. Pipeline base | Azure Repos + `azure-pipelines.yml` | Repo GitHub + `.github/workflows/devsecops.yml` |
| 4. SAST – SonarCloud | Extensión SonarCloud | Import org GitHub en SonarCloud + `mvn sonar:sonar` |
| 4.20 Tokens | Pipeline Variables | Settings → Secrets and variables → Actions |
| 5. SCA – Snyk | Tarea Snyk | Plugin de Maven: `mvn snyk:test` y `mvn snyk:monitor` |
| 6. DAST – OWASP ZAP | Tarea ZAP | ZAP 2.16.0 por línea de comandos (`zap.sh -cmd -quickurl`) contra Firing Range; el informe se publica como artefacto `zap-report` |
| 7. Caso E2E | Stages | Jobs con `needs:` |
| 8. Modular | Templates | Reusable workflows (`workflow_call`) |
| 9. Jira | Integración ADO–Jira | API REST de Jira desde el workflow |

## Progreso
- [x] Sección 3 – Build pipeline
- [x] Sección 4 – SAST (SonarCloud)
- [x] Sección 5 – SCA (Snyk)
- [x] Sección 6 – DAST (OWASP ZAP)
- [x] Sección 7 – Caso E2E
- [x] Sección 8 – Pipeline modular
- [ ] Sección 9 – Jira
