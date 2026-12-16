# Curso "DevSecOps with Azure DevOps" adaptado a GitHub Actions

| Sección del curso | Azure DevOps | GitHub |
|---|---|---|
| 3. Pipeline base | Azure Repos + `azure-pipelines.yml` | Repo GitHub + `.github/workflows/devsecops.yml` |
| 4. SAST – SonarCloud | Extensión SonarCloud | Import org GitHub en SonarCloud + `mvn sonar:sonar` |
| 4.20 Tokens | Pipeline Variables | Settings → Secrets and variables → Actions |
| 5. SCA – Snyk | Tarea Snyk | `snyk/actions/maven` |
| 6. DAST – OWASP ZAP | Tarea ZAP | App + Postgres en el runner y `zaproxy/action-*` contra localhost |
| 7. Caso E2E | Stages | Jobs con `needs:` |
| 8. Modular | Templates | Reusable workflows (`workflow_call`) |
| 9. Jira | Integración ADO–Jira | API REST de Jira desde el workflow |

## Progreso
- [x] Sección 3 – Build pipeline
- [ ] Sección 4 – SAST (SonarCloud)
- [ ] Sección 5 – SCA (Snyk)
- [ ] Sección 6 – DAST (OWASP ZAP)
- [ ] Sección 7 – Caso E2E
- [ ] Sección 8 – Pipeline modular
- [ ] Sección 9 – Jira
