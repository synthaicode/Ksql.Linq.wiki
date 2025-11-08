Purpose: Summarize Schema Registry usage and compatibility policies (Specific/Generic, decimals, nullable handling).

**Overview**

- Operate Schema Registry registration using Confluent official SerDes and Avro standard types.
- Use `ISpecificRecord` (SpecificRecord) and `GenericRecord` appropriately based on the use case.

**Policy**
- Serializer/Deserializer: `Confluent.SchemaRegistry.Serdes`
  - Stable schemas (code-generated types): use `ISpecificRecord` (SpecificAvroSerializer/Deserializer).
  - Dynamic schemas / temporary validation: use `GenericRecord` (GenericAvroSerializer/Deserializer).
- Subject naming / full name:
  - Align with DDL-side `KEY_AVRO_SCHEMA_FULL_NAME` / `VALUE_AVRO_SCHEMA_FULL_NAME` (or RecordNameStrategy).
- Decimal handling:
  - Use Avro `logicalType: "decimal"`. Ensure precision/scale matches the POCO/Specific type.

**Configuration**
- `KsqlDsl:SchemaRegistry:Url` is required.
- Producers/Consumers choose Specific/Generic SerDes according to the target type.
- Compatibility policy (FORWARD/STRICT, etc.) follows the Schema Registry settings; manage via versioning of shared POCO/Specific types.

**Operational Notes**
- Do not hardcode schema IDs. Resolve by record name/namespace and allow only compatibility-respecting changes.
- If POCO/Specific diverges from the schema, detect at startup/send. Fix in the shared POCO project while maintaining backward compatibility.
- Handle missing fields per policy with defaults/Optional; migrate incompatible changes according to the release plan.

**References**
- diffs: `diff_avro_decimal_fix_20250809.md`, `diff_avro_schema_fullname_20250901.md`, `diff_avro_missing_field_policy_20251019.md`

**Checklist**
- SR URL configured and application starts.
- Read/write succeeds for target topics.
- Unit/integration tests for decimal/Optional pass.


## Best practices (nullable and compatibility)
- For Avro nullable union fields, explicitly assign null for unset fields when building records (avoid default-resolution errors).
- DECIMAL(18,4) (bytes + logicalType) and DOUBLE are not backward-compatible under the same subject. To switch types, reset SR or use a different subject/topic.


