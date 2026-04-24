# DevOps Repo

Projelerimizin DevOps süreçlerinde kullandığı ortak konfigürasyonlar bu repoda yönetilir.
Bu repoda yalnızca `main` branch'i bulunur. Ortamlar dizin bazında yönetilir.

```bash
devops/
├── dev/                   # Dev ortamı konfigürasyonları
│   ├── [project1]/
│   │   ├── conf/
│   │   │   └── dev.conf   # Vault ayarları
│   │   └── project1-values.yaml
│   └── [project2]/
├── prod/                  # Prod ortamı konfigürasyonları
│   ├── [project1]/
│   │   ├── conf/
│   │   │   └── v1.conf    # Vault ayarları
│   │   └── project1-values.yaml
│   └── [project-n]/
├── test-v1/               # Test-v1 ortamı konfigürasyonları
├── test-v2/               # Test-v2 ortamı konfigürasyonları
└── templates/             # Ortak template'ler
```

## CONF dosyaları

```typescript
{{- with secret "secret/project1/dev" -}}
export NODE_ENV="{{ .Data.node_env }}";
export PG_PORT="{{ .Data.pg_port }}";
export PG_HOST="{{ .Data.pg_host }}";
export PG_DATABASE="{{ .Data.pg_database }}";
{{- end }}
```

Burada Vault'u konfigüre ederiz. Hangi secret'ın nereden alınacağı, hangi key'in hangi environment variable'a yazılacağı bu dosyalarda tanımlanır.

## values.yaml

Kubernetes ve Helm Chart ayarları bu dosyadan yönetilir.
Kaynak limitleri, replica sayısı, ingress kuralları, health check ayarları, Vault konfigürasyonu ve benzeri değerler burada tutulur.
Ayrıca Dockerfile içinde verdiğiniz başlangıç komutu da burada override edilir; gerçek start komutunu çoğu zaman burada tanımlamanız gerekir.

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
    parameters: # Görünür olmasını istediğiniz environment değerlerini buradan girebilirsiniz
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

Yukarıdaki `oidcatez` plugini, private endpoint'lere geçerli bir Bearer token olmadan gelen trafiğe izin vermez.
