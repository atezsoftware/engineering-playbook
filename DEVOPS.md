# DevOps Repo

Projelerimizin DevOps süreçlerinde kullanılan ve ihtiyaç duyulan kaynakları bu projede yönetilir.
Bu projede sadece `main` branch'i vardır. Environments dizin olarak yönetilir.

```bash
devops/
├── dev/                  # project configuration for dev targets
│   ├── [project1]/       # Parent folder for the project
│   │   ├── conf/
│   │   │   └── dev.conf  # vault settings
│   │   └── project1-values.yaml
│   └── [project2]/
├── prod/                 # project configuration for PROD targets
│   ├── [project1]/       # Parent folder for the project
│   │   ├── conf/
│   │   │   └── v1.conf   # vault settings
│   │   └── project1-values.yaml
│   └── [project-n]/      
├── test-v1/              # project configuration for TEST-v1 targets
├── test-v2/              # project configuration for TEST-v2 targets
└── templates/            # Ortak Templates

```

## CONF Files

```typescript
{{- with secret "secret/project1/dev" -}}
export NODE_ENV="{{ .Data.node_env }}";
export PG_PORT="{{ .Data.pg_port }}";
export PG_HOST="{{ .Data.pg_host }}";
export PG_DATABASE="{{ .Data.pg_database }}";
{{- end }}
```

Burada Vault'u configure ediyoruz, Vault'ta secretlari nereden alacağı, hangi keylerden alıp, hangi ENVIRONMENT değişkenlerine atacağı gösteriliyor.

## VALUES.yaml

Kubernetes ayarları (Helm Chart) buradan yönetiliyor.
Kaynak ayarları, pod sayısı, ingress kuralları, health check, vault config hepsi buradan yönetilir.
Ayrıca Dockerfile'da verdiğiniz start komutu burada ezilir, asıl start komutunu burada ayarlamanız gerekir.

```yaml
app:
  name: agsw
  namespace: agsw-dev
  env: dev
  replicas: 1
  mem_limits: 1450Mi
  cpu_limits: 500m
  mem_requests: 400Mi
  cpu_requests: 10m
  args:
    enabled: true
    commands:
      - "bash"
      - "-c"
      - "source /vault/secrets/config && npm start"
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 100%
      maxUnavailable: 0
  environment:
    enabled: true
    parameters:       # Görünür olmasını istediğiniz ENVIRONMENT değerlerini buradan girebilirsiniz 
      - name: "NOT_SO_SECRET_SETTING"
        value: "value"

ingress:
  enabled: true
  ingressClassName: kong
  hosts: 
  - dev-agsw.singlewindow.io
  port: 80
  public:
    enabled: true
    annotations:
      - key: konghq.com/strip-path
        value: "false"
    rules:
    - path: /api/v1-0/public
    - path: /api/v1-0/explorer
  private:
    enabled: true
    annotations:
      - key: konghq.com/plugins
        value: "oidcatez"
    rules:
    - path: /api/v1-0/(?!public|explorer)(.*)

```

yukarıdaki **oidcatez** plugini private endpointlere geçerli bir Bearer tokensız trafik geçişine izin vermez.
