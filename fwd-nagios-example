"""
Nagios & Forward Networks API Integration
==========================================
A Python module for interacting with both Nagios Core/XI REST API
and Forward Networks (Forward Enterprise) REST API.

Requirements:
    pip install requests urllib3

Usage:
    See examples at the bottom of this file or import as a module.
"""

import json
import logging
import os
from dataclasses import dataclass, field
from typing import Any, Optional
from urllib.parse import urljoin

import requests
from requests.auth import HTTPBasicAuth

# ─── Logging Setup ────────────────────────────────────────────────────────────

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
)
logger = logging.getLogger("nagios_forward_api")


# ─── Data Classes ─────────────────────────────────────────────────────────────

@dataclass
class NagiosConfig:
    """Configuration for the Nagios API connection."""
    base_url: str           # e.g. "http://nagios.example.com"
    username: str
    password: str
    api_key: Optional[str] = None   # Nagios XI uses an API key; Nagios Core uses basic auth
    verify_ssl: bool = True
    timeout: int = 30


@dataclass
class ForwardNetworksConfig:
    """Configuration for the Forward Networks API connection."""
    base_url: str           # e.g. "https://fwd.example.com"
    username: str
    password: str
    network_id: Optional[str] = None   # Default network/snapshot scope
    verify_ssl: bool = True
    timeout: int = 30


# ─── Nagios API Client ────────────────────────────────────────────────────────

class NagiosAPIClient:
    """
    Client for Nagios Core (via JSON CGI) and Nagios XI REST API.

    Nagios XI endpoint: /nagiosxi/api/v1/
    Nagios Core CGI:    /nagios/cgi-bin/statusjson.cgi
    """

    def __init__(self, config: NagiosConfig):
        self.config = config
        self.session = requests.Session()
        self.session.verify = config.verify_ssl
        if config.api_key:
            # Nagios XI: pass API key as query param
            self.session.params = {"apikey": config.api_key}
        else:
            self.session.auth = HTTPBasicAuth(config.username, config.password)

    # ── Helpers ────────────────────────────────────────────────────────────

    def _xi_url(self, path: str) -> str:
        return urljoin(self.config.base_url, f"/nagiosxi/api/v1/{path.lstrip('/')}")

    def _cgi_url(self, cgi: str) -> str:
        return urljoin(self.config.base_url, f"/nagios/cgi-bin/{cgi}")

    def _get(self, url: str, params: dict = None) -> dict:
        try:
            resp = self.session.get(url, params=params, timeout=self.config.timeout)
            resp.raise_for_status()
            return resp.json()
        except requests.exceptions.HTTPError as e:
            logger.error("Nagios HTTP error: %s — %s", e, e.response.text[:300])
            raise
        except requests.exceptions.RequestException as e:
            logger.error("Nagios request failed: %s", e)
            raise

    def _post(self, url: str, data: dict = None, json_body: dict = None) -> dict:
        try:
            resp = self.session.post(
                url, data=data, json=json_body, timeout=self.config.timeout
            )
            resp.raise_for_status()
            return resp.json()
        except requests.exceptions.HTTPError as e:
            logger.error("Nagios POST error: %s — %s", e, e.response.text[:300])
            raise

    # ── Nagios XI Endpoints ────────────────────────────────────────────────

    def xi_get_hosts(self, host_name: str = None, **filters) -> dict:
        """Return host objects from Nagios XI."""
        params = {k: v for k, v in filters.items()}
        if host_name:
            params["host_name"] = host_name
        return self._get(self._xi_url("objects/hoststatus"), params)

    def xi_get_services(self, host_name: str = None, service_description: str = None, **filters) -> dict:
        """Return service objects from Nagios XI."""
        params = {k: v for k, v in filters.items()}
        if host_name:
            params["host_name"] = host_name
        if service_description:
            params["service_description"] = service_description
        return self._get(self._xi_url("objects/servicestatus"), params)

    def xi_get_alerts(self, count: int = 50) -> dict:
        """Return recent alerts from Nagios XI."""
        return self._get(self._xi_url("objects/statehistory"), {"count": count})

    def xi_acknowledge_host(self, host_name: str, comment: str, sticky: bool = True) -> dict:
        """Acknowledge a host problem in Nagios XI."""
        payload = {
            "host_name": host_name,
            "comment": comment,
            "sticky": int(sticky),
            "notify": 1,
            "persistent": 0,
        }
        return self._post(self._xi_url("cmd/acknowledgement/add/host"), data=payload)

    def xi_acknowledge_service(self, host_name: str, service_description: str, comment: str) -> dict:
        """Acknowledge a service problem in Nagios XI."""
        payload = {
            "host_name": host_name,
            "service_description": service_description,
            "comment": comment,
            "sticky": 1,
            "notify": 1,
            "persistent": 0,
        }
        return self._post(self._xi_url("cmd/acknowledgement/add/service"), data=payload)

    def xi_schedule_downtime(
        self,
        host_name: str,
        start_time: int,
        end_time: int,
        comment: str,
        service_description: str = None,
        child_options: int = 0,
    ) -> dict:
        """Schedule host or service downtime (epoch timestamps)."""
        if service_description:
            url = self._xi_url("cmd/downtime/schedule/service")
            payload = {
                "host_name": host_name,
                "service_description": service_description,
                "start_time": start_time,
                "end_time": end_time,
                "comment": comment,
                "fixed": 1,
                "duration": end_time - start_time,
                "triggered_by": 0,
            }
        else:
            url = self._xi_url("cmd/downtime/schedule/host")
            payload = {
                "host_name": host_name,
                "start_time": start_time,
                "end_time": end_time,
                "comment": comment,
                "fixed": 1,
                "duration": end_time - start_time,
                "triggered_by": 0,
                "child_options": child_options,
            }
        return self._post(url, data=payload)

    def xi_get_system_status(self) -> dict:
        """Return overall Nagios XI system status."""
        return self._get(self._xi_url("system/status"))

    # ── Nagios Core CGI Endpoints ──────────────────────────────────────────

    def core_get_host_status(self, host_name: str = None) -> dict:
        """Query Nagios Core status JSON CGI for hosts."""
        params = {"query": "host"}
        if host_name:
            params["hostname"] = host_name
        return self._get(self._cgi_url("statusjson.cgi"), params)

    def core_get_service_status(self, host_name: str = None) -> dict:
        """Query Nagios Core status JSON CGI for services."""
        params = {"query": "servicelist"}
        if host_name:
            params["hostname"] = host_name
        return self._get(self._cgi_url("statusjson.cgi"), params)

    def core_get_hostgroup(self, group_name: str) -> dict:
        """Return members of a Nagios Core host group."""
        return self._get(self._cgi_url("statusjson.cgi"), {
            "query": "hostgroup",
            "hostgroup": group_name,
        })


# ─── Forward Networks API Client ─────────────────────────────────────────────

class ForwardNetworksClient:
    """
    Client for the Forward Networks (Forward Enterprise) REST API.

    Docs: https://app.forwardnetworks.com/api/docs/

    Key concepts:
      - Network   : a logical grouping of devices (network_id)
      - Snapshot  : a point-in-time capture of the network state
      - Check     : a network assurance check/query
    """

    def __init__(self, config: ForwardNetworksConfig):
        self.config = config
        self.session = requests.Session()
        self.session.verify = config.verify_ssl
        self.session.auth = HTTPBasicAuth(config.username, config.password)
        self.session.headers.update({"Accept": "application/json"})

    # ── Helpers ────────────────────────────────────────────────────────────

    def _url(self, path: str) -> str:
        return urljoin(self.config.base_url, f"/api/{path.lstrip('/')}")

    def _get(self, path: str, params: dict = None) -> Any:
        url = self._url(path)
        try:
            resp = self.session.get(url, params=params, timeout=self.config.timeout)
            resp.raise_for_status()
            return resp.json()
        except requests.exceptions.HTTPError as e:
            logger.error("Forward Networks HTTP error: %s — %s", e, e.response.text[:300])
            raise
        except requests.exceptions.RequestException as e:
            logger.error("Forward Networks request failed: %s", e)
            raise

    def _post(self, path: str, json_body: dict = None) -> Any:
        url = self._url(path)
        try:
            resp = self.session.post(url, json=json_body, timeout=self.config.timeout)
            resp.raise_for_status()
            return resp.json()
        except requests.exceptions.HTTPError as e:
            logger.error("Forward Networks POST error: %s — %s", e, e.response.text[:300])
            raise

    def _delete(self, path: str) -> Any:
        url = self._url(path)
        try:
            resp = self.session.delete(url, timeout=self.config.timeout)
            resp.raise_for_status()
            return resp.json() if resp.content else {}
        except requests.exceptions.HTTPError as e:
            logger.error("Forward Networks DELETE error: %s", e)
            raise

    # ── Networks ───────────────────────────────────────────────────────────

    def get_networks(self) -> list:
        """Return all networks accessible to the authenticated user."""
        return self._get("networks")

    def get_network(self, network_id: str = None) -> dict:
        """Return details for a specific network."""
        nid = network_id or self.config.network_id
        return self._get(f"networks/{nid}")

    # ── Snapshots ──────────────────────────────────────────────────────────

    def get_snapshots(self, network_id: str = None) -> list:
        """Return snapshots for a network, newest first."""
        nid = network_id or self.config.network_id
        return self._get(f"networks/{nid}/snapshots")

    def get_latest_snapshot(self, network_id: str = None) -> dict:
        """Return the most recent snapshot for the network."""
        snapshots = self.get_snapshots(network_id)
        if not snapshots:
            raise ValueError("No snapshots found for network.")
        # Forward Networks returns snapshots sorted newest-first
        return snapshots[0]

    def collect_snapshot(self, network_id: str = None) -> dict:
        """Trigger a new network collection (snapshot)."""
        nid = network_id or self.config.network_id
        return self._post(f"networks/{nid}/snapshots")

    # ── Devices ────────────────────────────────────────────────────────────

    def get_devices(self, snapshot_id: str, network_id: str = None) -> list:
        """Return all devices in a snapshot."""
        nid = network_id or self.config.network_id
        return self._get(f"networks/{nid}/snapshots/{snapshot_id}/devices")

    def get_device(self, snapshot_id: str, device_id: str, network_id: str = None) -> dict:
        """Return details for a single device."""
        nid = network_id or self.config.network_id
        return self._get(f"networks/{nid}/snapshots/{snapshot_id}/devices/{device_id}")

    def search_devices(self, snapshot_id: str, query: str, network_id: str = None) -> list:
        """Search devices by name or IP address substring."""
        devices = self.get_devices(snapshot_id, network_id)
        q = query.lower()
        return [
            d for d in devices
            if q in d.get("name", "").lower()
            or q in d.get("mgmtIp", "").lower()
        ]

    # ── Path Search ────────────────────────────────────────────────────────

    def path_search(
        self,
        snapshot_id: str,
        src_ip: str,
        dst_ip: str,
        src_port: Optional[int] = None,
        dst_port: Optional[int] = None,
        ip_proto: Optional[int] = None,
        network_id: str = None,
    ) -> dict:
        """
        Run a forward path search between two IPs.

        Args:
            snapshot_id : snapshot to query
            src_ip      : source IP address (CIDR or host)
            dst_ip      : destination IP address (CIDR or host)
            src_port    : optional TCP/UDP source port
            dst_port    : optional TCP/UDP destination port
            ip_proto    : optional IP protocol number (6=TCP, 17=UDP)
        """
        nid = network_id or self.config.network_id
        payload: dict = {
            "srcIp": src_ip,
            "dstIp": dst_ip,
        }
        if src_port is not None:
            payload["srcPort"] = src_port
        if dst_port is not None:
            payload["dstPort"] = dst_port
        if ip_proto is not None:
            payload["ipProto"] = ip_proto

        return self._post(
            f"networks/{nid}/snapshots/{snapshot_id}/pathSearch",
            json_body=payload,
        )

    # ── Network Checks / Assurance ─────────────────────────────────────────

    def get_checks(self, network_id: str = None) -> list:
        """Return all network assurance checks for a network."""
        nid = network_id or self.config.network_id
        return self._get(f"networks/{nid}/checks")

    def get_check_result(self, check_id: str, snapshot_id: str, network_id: str = None) -> dict:
        """Return the result of a specific check against a snapshot."""
        nid = network_id or self.config.network_id
        return self._get(f"networks/{nid}/checks/{check_id}/results/{snapshot_id}")

    def run_nqe_query(self, snapshot_id: str, query: str, network_id: str = None) -> dict:
        """
        Execute a Network Query Engine (NQE) query against a snapshot.

        Args:
            snapshot_id : target snapshot ID
            query       : NQE query string (FWD Query Language)
        """
        nid = network_id or self.config.network_id
        return self._post(
            f"networks/{nid}/snapshots/{snapshot_id}/nqe",
            json_body={"query": query},
        )

    # ── Intent Checks ──────────────────────────────────────────────────────

    def get_intent_checks(self, network_id: str = None) -> list:
        """Return intent-based security checks."""
        nid = network_id or self.config.network_id
        return self._get(f"networks/{nid}/intentChecks")

    def get_intent_check_result(
        self, check_id: str, snapshot_id: str, network_id: str = None
    ) -> dict:
        nid = network_id or self.config.network_id
        return self._get(
            f"networks/{nid}/intentChecks/{check_id}/results/{snapshot_id}"
        )


# ─── Combined Workflow Helper ─────────────────────────────────────────────────

class NagiosForwardIntegration:
    """
    Higher-level helper that bridges Nagios alerts with Forward Networks
    path analysis — e.g., when a Nagios host goes down, automatically
    run a Forward Networks path search to diagnose reachability.
    """

    def __init__(self, nagios: NagiosAPIClient, forward: ForwardNetworksClient):
        self.nagios = nagios
        self.forward = forward

    def diagnose_host_down(
        self,
        host_name: str,
        management_ip: str,
        network_id: str = None,
        gateway_ip: str = "8.8.8.8",
    ) -> dict:
        """
        When Nagios reports a host down, fetch its path analysis
        from Forward Networks to surface the root cause.

        Returns a combined diagnostic dict.
        """
        logger.info("Diagnosing host down: %s (%s)", host_name, management_ip)

        # 1. Get host status from Nagios XI
        try:
            nagios_status = self.nagios.xi_get_hosts(host_name=host_name)
        except Exception as e:
            nagios_status = {"error": str(e)}

        # 2. Get the latest Forward Networks snapshot
        try:
            snapshot = self.forward.get_latest_snapshot(network_id)
            snapshot_id = snapshot.get("id") or snapshot.get("snapshotId")
        except Exception as e:
            return {
                "host": host_name,
                "nagios_status": nagios_status,
                "forward_networks": {"error": f"Could not get snapshot: {e}"},
            }

        # 3. Run path search from the host's management IP toward the gateway
        try:
            path_result = self.forward.path_search(
                snapshot_id=snapshot_id,
                src_ip=management_ip,
                dst_ip=gateway_ip,
                network_id=network_id,
            )
        except Exception as e:
            path_result = {"error": str(e)}

        return {
            "host": host_name,
            "management_ip": management_ip,
            "snapshot_id": snapshot_id,
            "nagios_status": nagios_status,
            "forward_path_search": path_result,
        }

    def get_compliance_summary(self, network_id: str = None) -> dict:
        """
        Pull Forward Networks intent check results and summarise
        pass/fail counts alongside Nagios system health.
        """
        checks = self.forward.get_intent_checks(network_id)
        snapshot = self.forward.get_latest_snapshot(network_id)
        snapshot_id = snapshot.get("id") or snapshot.get("snapshotId")

        passed, failed, errors = 0, 0, 0
        for chk in checks:
            chk_id = chk.get("id")
            try:
                result = self.forward.get_intent_check_result(chk_id, snapshot_id, network_id)
                status = result.get("result", {}).get("status", "").lower()
                if status == "pass":
                    passed += 1
                else:
                    failed += 1
            except Exception:
                errors += 1

        try:
            nagios_sys = self.nagios.xi_get_system_status()
        except Exception as e:
            nagios_sys = {"error": str(e)}

        return {
            "forward_networks": {
                "snapshot_id": snapshot_id,
                "intent_checks": {
                    "total": len(checks),
                    "passed": passed,
                    "failed": failed,
                    "errors": errors,
                },
            },
            "nagios_system": nagios_sys,
        }


# ─── Example Usage ────────────────────────────────────────────────────────────

if __name__ == "__main__":

    # ── Configure Nagios ──────────────────────────────────────────────────
    nagios_cfg = NagiosConfig(
        base_url=os.getenv("NAGIOS_BASE_URL", "http://nagios.example.com"),
        username=os.getenv("NAGIOS_USER", "nagiosadmin"),
        password=os.getenv("NAGIOS_PASS", "secret"),
        api_key=os.getenv("NAGIOS_API_KEY"),   # XI only; leave None for Core
        verify_ssl=False,
    )

    # ── Configure Forward Networks ────────────────────────────────────────
    fwd_cfg = ForwardNetworksConfig(
        base_url=os.getenv("FWD_BASE_URL", "https://fwd.example.com"),
        username=os.getenv("FWD_USER", "admin"),
        password=os.getenv("FWD_PASS", "secret"),
        network_id=os.getenv("FWD_NETWORK_ID", "123456"),
        verify_ssl=False,
    )

    # ── Instantiate clients ───────────────────────────────────────────────
    nagios_client = NagiosAPIClient(nagios_cfg)
    fwd_client    = ForwardNetworksClient(fwd_cfg)
    integration   = NagiosForwardIntegration(nagios_client, fwd_client)

    print("=" * 60)
    print("  Nagios + Forward Networks API Integration Demo")
    print("=" * 60)

    # Example 1: List all Nagios XI hosts
    print("\n[1] Fetching all hosts from Nagios XI...")
    try:
        hosts = nagios_client.xi_get_hosts()
        print(json.dumps(hosts, indent=2))
    except Exception as e:
        print(f"  Error: {e}")

    # Example 2: List Forward Networks networks
    print("\n[2] Fetching Forward Networks networks...")
    try:
        networks = fwd_client.get_networks()
        print(json.dumps(networks, indent=2))
    except Exception as e:
        print(f"  Error: {e}")

    # Example 3: Get latest snapshot
    print("\n[3] Fetching latest snapshot...")
    try:
        snap = fwd_client.get_latest_snapshot()
        snap_id = snap.get("id") or snap.get("snapshotId")
        print(f"  Snapshot ID: {snap_id}")
    except Exception as e:
        print(f"  Error: {e}")
        snap_id = None

    # Example 4: Run a path search
    if snap_id:
        print("\n[4] Running path search 10.0.0.1 → 10.0.0.254 ...")
        try:
            path = fwd_client.path_search(
                snapshot_id=snap_id,
                src_ip="10.0.0.1",
                dst_ip="10.0.0.254",
                ip_proto=6,
                dst_port=443,
            )
            print(json.dumps(path, indent=2))
        except Exception as e:
            print(f"  Error: {e}")

    # Example 5: Combined host-down diagnosis
    print("\n[5] Running combined host-down diagnosis...")
    try:
        diagnosis = integration.diagnose_host_down(
            host_name="router-core-01",
            management_ip="192.168.1.1",
        )
        print(json.dumps(diagnosis, indent=2))
    except Exception as e:
        print(f"  Error: {e}")

    # Example 6: Compliance summary
    print("\n[6] Generating compliance summary...")
    try:
        summary = integration.get_compliance_summary()
        print(json.dumps(summary, indent=2))
    except Exception as e:
        print(f"  Error: {e}")