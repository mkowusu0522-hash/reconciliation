# Reconciliation Layer (Initial Windows Host)

Purpose:
- Host-neutral observational layer for bounded cross-host evidence visibility.

This layer is:
- read-only bridge surface
- append-only snapshot export area
- evidence-only
- non-operational
- non-authoritative

This layer is not:
- runtime authority
- synchronization engine
- bidirectional merge layer
- distributed runtime

Initial physical location:
- Windows host at C:/Users/mkowu/OneDrive/reconciliation

Safety invariants:
- no mutation of active runtime authority
- no Ubuntu execution side effects
- no hidden automation
- explicit manifests for each export batch
