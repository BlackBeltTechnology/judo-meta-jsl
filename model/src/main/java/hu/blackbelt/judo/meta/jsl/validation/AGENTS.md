# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/jsl/validation`

Xtend validator for the JSL DSL. Issue codes are `ISSUE_CODE_PREFIX` plus a short name.

| File | Purpose |
| --- | --- |
| `JslDslValidator.xtend` | `JslDslValidator` extends `AbstractJslDslValidator`: `@Check` methods such as `checkCyclicEntityRequired`, `checkArgument`, `checkEntityName`. Issue codes `DUPLICATE_MODEL`, `HIERARCHY_CYCLE`, `EXPRESSION_CYCLE`. `INVALID_IDENTITY_MAPPING` reuses the code string of `INVALID_FIELD_MAPPING`, so both report the same code. Limits: `MEMBER_NAME_LENGTH_MAX` 128, `PRECISION_MAX_VALUE` 15. |
