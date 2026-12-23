# Frontend GitOps config
Argo CD смотрит на k8s/ в этом репозитории. frontend.yaml содержит Deployment и Service.
CI из frontend app меняет здесь тег image после успешного push в Docker Hub.
argocd-app.yaml создаёт Application для локального кластера с auto-sync и selfHeal.
