# Xiaobei 0975B-F Workbench Visible Presentation Candidate V0 Review

This review area contains `0975B-0975F`.

## Scope

This package creates a readonly Workbench presentation viewmodel candidate for template preference recommendations. It does not modify Workbench UI, frontend, backend, runtime, provider, memory, database, route, or endpoint.

## Stage Summary

```text
0975B=GATE_PASS
0975C=PASS
0975D=PASS
0975E=GATE_PASS
0975F=SEALED
VIEWMODEL_CARD_COUNT=2
VISIBLE_PRESENTATION_APPLY_PERFORMED=false
NEXT_STAGE=0976A_TEMPLATE_PREFERENCE_WORKBENCH_VISIBLE_UI_APPLY_SCOPE_CONTRACT
NEXT_STAGE_REQUIRES_EXPLICIT_DECISION=true
```

## Validation

```powershell
python -m py_compile scripts/validate_template_preference_workbench_visible_presentation_*0975*.py
python scripts/validate_template_preference_workbench_visible_presentation_candidate_v0_seal_0975F.py --root . --external-dir reports/0975F_TEMPLATE_PREFERENCE_WORKBENCH_VISIBLE_PRESENTATION_CANDIDATE_V0_SEAL_20260607_093419
```

Expected marker:

```text
ALL_0975F_TEMPLATE_PREFERENCE_WORKBENCH_VISIBLE_PRESENTATION_CANDIDATE_V0_SEAL_CHECKS_OK
```
