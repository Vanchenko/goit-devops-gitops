# goit-devops-gitops

GitOps-репозиторій для lesson-8-9 курсу GoIT DevOps.

- `charts/django-app` — Helm-чарт Django-застосунку (Deployment, Service, ConfigMap, HPA, PostgreSQL).
- Argo CD стежить за гілкою `main` і автоматично синхронізує чарт у кластері EKS.
- Jenkins pipeline після кожного збирання образу оновлює `image.repository` та `image.tag`
  у `charts/django-app/values.yaml` і пушить коміт сюди.

Код інфраструктури та Jenkinsfile: https://github.com/Vanchenko/goit-devops/tree/lesson-8-9
