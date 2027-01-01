# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/jsl/validation`

Xtend validator for the JSL DSL. Issue codes are `ISSUE_CODE_PREFIX` plus a short name.

| File | Purpose |
| --- | --- |
| `JslDslValidator.xtend` | `JslDslValidator` extends `AbstractJslDslValidator`: `@Check` methods such as `checkCyclicEntityRequired`, `checkArgument`, `checkEntityName`. Issue codes `DUPLICATE_MODEL`, `HIERARCHY_CYCLE`, `EXPRESSION_CYCLE`. Constants `INVALID_IDENTITY_MAPPING` and `INVALID_FIELD_MAPPING` hold the same code string; no check uses either. Limits: `MEMBER_NAME_LENGTH_MAX` 128, `PRECISION_MAX_VALUE` 15. |
