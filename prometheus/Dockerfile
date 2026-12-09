FROM prom/prometheus:v3.5.0
COPY prometheus.yml alerts.yml /etc/prometheus/

HEALTHCHECK --interval=10s --timeout=3s --retries=3 \
    CMD wget -q -O /dev/null http://127.0.0.1:9090/-/healthy || exit 1
