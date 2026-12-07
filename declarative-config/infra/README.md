# Infrastructure configuration moved

The `jedarden/declarative-config` repository is the single source of truth for SEAM
infrastructure. Use
`declarative-config/k8s/rs-manager/{seam,seam-retirement-evaluator}/`; the
associated OpenBao WorkflowTemplates lived under
`declarative-config/k8s/iad-ci/argo-workflows/` on iad-ci, which is retired
(2026-12-08); they are one-shot admin workflows to retire or re-create on
ardenone-cluster on demand (`declarative-config/docs/spot-exit/ci-move-list.md`
section 1e, `declarat-33d4f455`).

Do not restore staging copies in this repository.

This pointer is enforced by `internal/pointerguard`: `go test
./internal/pointerguard/` fails if a manifest reappears in this tree or a
document treats the removed copies as deployment sources.
