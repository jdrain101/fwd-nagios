NagiosAPIClient — covers both Nagios XI and Nagios Core:

xi_get_hosts() / xi_get_services() — poll host/service status
xi_get_alerts() — fetch recent state history
xi_acknowledge_host/service() — programmatic acknowledgement
xi_schedule_downtime() — host or service downtime windows
xi_get_system_status() — overall XI health
core_get_host_status() / core_get_service_status() — Nagios Core CGI JSON

ForwardNetworksClient — wraps the Forward Enterprise REST API:

get_networks() / get_snapshots() / get_latest_snapshot() — navigation
collect_snapshot() — trigger a new network collection
get_devices() / search_devices() — device inventory
path_search() — forward/bidirectional reachability analysis
run_nqe_query() — execute NQE (Forward Query Language) queries
get_intent_checks() / get_intent_check_result() — assurance checks

NagiosForwardIntegration — a combined workflow layer:

diagnose_host_down() — when Nagios flags a host down, automatically runs a Forward Networks path search from that host's management IP to surface the root cause

get_compliance_summary() — aggregates Forward intent check pass/fail with Nagios system health

Setup: configure via environment variables (NAGIOS_BASE_URL, FWD_BASE_URL, etc.) or pass values directly into the config dataclasses.