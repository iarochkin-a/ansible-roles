# ansible-rolesgit pull --rebase origin main
start_services_v1.yml    # запуск сервисов corosync, pveproxy, spiceproxy, pvestatd, pve-cluster

start_services_v2.yml    # запуск сервисов proxysql-crm, proxysql-dnm

stop_services_v1.yml     # остановка сервисов corosync, pveproxy, spiceproxy, pvestatd, pve-cluster

stop_services_v2.yml     # остановка сервисов proxysql-crm, proxysql-dnm

restart_services_v1.yml  # перезагрузка сервисов corosync, pveproxy, spiceproxy, pvestatd, pve-cluster
