# citadel Onboarding

Read `AGENTS.md` first; the managed gn-ten section is the repo contract.
`CLAUDE.md` must stay a one-line compatibility shim containing `@AGENTS.md`.

## Owns

Typed Brain kernel, DomainSurface, policy packets, authority posture, structured
host ingress, and governance compilation.

## Does Not Own

Durable review truth, connector credential lifecycle, lower execution lanes,
raw semantic interpretation, or product UI.

## First Task

```bash
cd "$(git rev-parse --show-toplevel)"
mix ci
cd ../stack_lab
mix gn_ten.plan --repo citadel
```

## Proofs

StackLab owns assembled proof. Use `stack_lab/proof_matrix.yml`
and `stack_lab/docs/gn_ten_proof_matrix.md`.

## Common Changes

Keep commands typed at the boundary. If a lower primitive is missing, add the
lower failing test in the owning repo before widening Citadel.
