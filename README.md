# Retail: keep checkout separate from the catalog

A store needs one checkout client to reach the synthetic payment page. Staff and guests need only the catalog. Three inbound router ACLs permit the assigned HTTP destination and deny other routed IP traffic.

**Observed outcome.** The till fetched the payment marker; staff and guest fetched the catalog marker. Both non-till payment requests and the till’s catalog request timed out. Guest-to-till ping failed. The enforcing ACL counters increased during each denied transaction, including after reopening.

[PCI SSC’s segmentation guidance](https://blog.pcisecuritystandards.org/assessor-viewpoint-scoping-and-segmentation-guidance) explains why isolation must be tested. This simulation uses no payment information and is not a PCI assessment.

## Reading the topology

![PC1 is the till on VLAN 10, PC2 staff on 20 and PC3 a guest on 30. SRV1 and SRV2 are the payment and catalog servers on VLAN 40. SW1 trunks the four VLANs to R1.](evidence/topology.png)

PC1 is the till on VLAN 10, PC2 staff on 20 and PC3 a guest on 30. SRV1 and SRV2 are the payment and catalog servers on VLAN 40. SW1 trunks the four VLANs to R1.

G = GigabitEthernet; F = FastEthernet. Hosts use F0. The address table describes the checked-in intent.

| Device | IPv4 interfaces (CIDR) | Gateway |
|---|---|---|
| R1 | G0/0.10 10.3.10.1/24; G0/0.20 10.3.20.1/24; G0/0.30 10.3.30.1/24; G0/0.40 10.3.40.1/24 | — |
| PC1 | F0 10.3.10.11/24 | 10.3.10.1 |
| PC2 | F0 10.3.20.11/24 | 10.3.20.1 |
| PC3 | F0 10.3.30.11/24 | 10.3.30.1 |
| SRV1 | F0 10.3.40.10/24 | 10.3.40.1 |
| SRV2 | F0 10.3.40.11/24 | 10.3.40.1 |

| Endpoint | Peer | Cable |
|---|---|---|
| R1 G0/0 | SW1 G0/1 | straight |
| SW1 F0/1 | PC1 F0 | straight |
| SW1 F0/2 | PC2 F0 | straight |
| SW1 F0/3 | PC3 F0 | straight |
| SW1 F0/4 | SRV1 F0 | straight |
| SW1 F0/5 | SRV2 F0 | straight |

## Rebuild offline

Use Python 3.11+, Git and [uv](https://docs.astral.sh/uv/guides/tools/). Run from this repository. The first build downloads the isolated Python 3.13 / Ansible Core 2.19.5 tool environment if needed. Python derives the address plan with strict IPv4 network arithmetic. Ansible writes a native PTBuilder plan on localhost. It never connects to simulated devices.

```sh
set -e
python3 lab.py build
before=$(sha256sum build/plan.json)
python3 lab.py build  # localhost recap: changed=0
test "$before" = "$(sha256sum build/plan.json)"
python3 lab.py check build/plan.json
python3 -m unittest -q test_lab
sha256sum build/plan.json lab.pkt
```

Compare both hashes with [the captured results](evidence/results.json). A failed build is not deployable. Editing `intent.json` changes the rendered design, not the included Packet Tracer snapshot; regenerate addresses in the probes if you renumber it.

## Replay in Packet Tracer

Use Packet Tracer 9.0.1.0858 with the [PTBuilder MCP](https://github.com/mats2208/mcp-packet-tracer). The blocks below show tool names and JSON arguments, not shell commands. To inspect the saved network, open `lab.pkt` in a dedicated session, run `pt_fast_forward {}` in Realtime and skip directly to the baseline probes. Do **not** reconfigure the saved network first.

1. Before building from scratch, check `pt_bridge_status`, `pt_query_topology`, `pt_project_metadata`, `pt_canvas_info` and the visible canvas. Use a dedicated blank project; preserve it with `pt_save_project` in a new directory, overwrite disabled. Never replace someone else's work. Deploy one lab at a time.
2. Set `plan_json` to the complete UTF-8 **string** read from `build/plan.json`. Pass that same argument to `pt_validate_plan`, then `pt_generate_configs` and finally `pt_live_deploy`. Stop on errors, rejected commands or mismatched counts (7 devices, 6 links). Advance time with `pt_fast_forward {}`. On failure correct the input and rebuild from the clean baseline, not a partial deployment.
3. Set up the services below only after a new deployment.

```text
pt_server_http {"device":"SRV1","enable":true,"pages":{"index.html":"<html><body>netlab-03-SRV1</body></html>"}}
pt_server_http {"device":"SRV2","enable":true,"pages":{"index.html":"<html><body>netlab-03-SRV2</body></html>"}}
```

4. Compare `pt_export_topology {}` with the port table, `pt_diff` with that same `plan_json`, and `pt_health_check {}` with the recorded checks. Ignore only the implicit power object and unnumbered layer-2 ports (including the physical router trunk; its tagged subinterfaces own the addresses). Expect no duplicate IPs or failed physical links.

### Baseline probes

```text
pt_read_vlans {"switch":"SW1"}
pt_cli {"device":"SW1","commands":["enable","show interfaces trunk"]}
pt_read_acl {"device":"R1"}
pt_read_routes {"device":"R1"}
pt_web_browser {"device":"PC1","url":"http://10.3.40.10"}
pt_web_browser {"device":"PC2","url":"http://10.3.40.11"}
pt_web_browser {"device":"PC3","url":"http://10.3.40.11"}
pt_web_browser {"device":"PC2","url":"http://10.3.40.10"}
pt_verify_connectivity {"from_device":"R1","to_ip":"10.3.10.11"}
pt_cli {"device":"R1","commands":["enable","show access-lists"]}
pt_web_browser {"device":"PC3","url":"http://10.3.40.10"}
pt_web_browser {"device":"PC1","url":"http://10.3.40.11"}
pt_verify_connectivity {"from_device":"PC3","to_ip":"10.3.10.11"}
pt_send_pdu {"source":"R1","destination":"PC1","simulation":true,"steps":12}
pt_simulation_mode {"on":false}
```

Read `show access-lists` immediately before and after **each** prohibited request. A browser timeout alone is inconclusive. Compare the permitted request to that same server. For the gateway ping control, ACL 101 also blocks the till’s echo replies: inspect the simulation trace to confirm PC1 received the request and sent an echo reply before R1 dropped it. Return to Realtime even on a trace error. The successful till-to-payment web request independently establishes endpoint health.

### Rebuild the editable diagram

The saved project already contains the store story, access matrix and VLAN role cards. On a **fresh deployment only**, load [presentation.json](presentation.json). Pass its `description` to `pt_project_metadata`, then pass each object in `notes` directly to `pt_add_note` in order. Keep the HTML intact. These notes label the supplied design; update addresses and policy labels if you change it.

Layout inspiration: [color-coded VLAN groups](https://github.com/dretcanu/enterprise-campus-network-design/blob/HEAD/diagrams/enterprise-topology.png).

### Persistence and scope

After all normal checks pass, call `pt_cli` with `commands=["enable","write memory"]` on R1, SW1. Require IOS confirmation. Save with `pt_save_project(filename="lab.pkt", directory=<new absolute directory>, overwrite=false)`, check its nonzero size, then `pt_open_project(path=<absolute saved file>)`. Advance time, repeat the inventory and normal probes without setup, and capture `pt_screenshot(filename="netlab-03-retail-segmentation")`. Verify project identity before restoring the clean baseline.

[Evidence by phase](evidence/results.json) includes the observed HTTP bodies, control-plane readings and artifact hashes. A tool success flag alone is not an application test. The two servers share a VLAN; this design does not isolate them from one another or implement a payment system.
