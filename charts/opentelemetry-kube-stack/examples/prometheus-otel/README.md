# Prometheus Replacement example
This example contains files to allow a user to replace an installation of kube-prometheus-stack. The opentelemetry-kube-stack chart aims to make the replacement process straightforward by utilizing the target allocator to pull any servicemonitors and podmonitors.

> [!INFO]
> This chart has most of the same configurations as the kube-prometheus-stack chart. The kubelet has no Service that a ServiceMonitor could select, so with `kubelet.enabled: true` the chart creates `ScrapeConfig` resources that use Kubernetes node discovery. The target allocator selects them through `prometheusCR.scrapeConfigSelector`. A `ScrapeConfig` cannot reference files, so the `kubelet` scrape class in `prometheusCR.scrapeClasses` adds the collector's service account token and CA file. If you'd like to avoid ScrapeConfig resources altogether, it's recommended to use the kubelet receiver in the opentelemetry collector.
