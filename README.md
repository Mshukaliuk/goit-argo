# goit-argo

Публічний GitOps-репозиторій для Kubernetes-маніфестів, який відстежується Argo CD через `ApplicationSet` (генератор Git Directory із патерном `namespace/*`).

## Структура репозиторію

```text
goit-argo/
├── namespace/
│   ├── application/
│   │   ├── demo-nginx.yaml
│   │   └── ns.yaml
│   └── infra-tools/
│       └── ns.yaml
└── README.md
```

## Призначення директорій

- `namespace/infra-tools/` — опис namespace `infra-tools`, у якому працює Argo CD (із захисними анотаціями `Delete=false,Prune=false`, щоб уникнути випадкового видалення namespace).
- `namespace/application/` — опис namespace `application` та демозастосунку `demo-nginx` (2 репліки `nginx:1.27-alpine`).

## Як працює GitOps-синхронізація

Будь-яка піддиректорія в `namespace/*` автоматично перетворюється `ApplicationSet`-ом на окремий Argo CD `Application` з увімкненою автоматичною синхронізацією (`prune: true`, `selfHeal: true`). Після `git push` змін у цей репозиторій Argo CD автоматично застосовує їх у кластері EKS.
