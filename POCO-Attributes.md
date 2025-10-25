**POCO Attributes**

- Use attributes on your entity classes (POCOs) to declare how they map to Kafka/ksqlDB.

## Design note: POCO projects and schema/versioning
Unlike EF targeting relational DBs, ksqlDB requires you to manage message schemas explicitly. Define and evolve schemas in code with attributes and keep POCOs stable across applications by placing them in a shared contracts project when needed. Coordinate changes with Schema Registry compatibility and ksqlDB DDL so producers/consumers remain compatible.

**Attributes**
- `[KsqlTopic(name)]`: Bind the POCO to a Kafka topic.
  - Example: `[KsqlTopic("orders")]`
  - Topic partition/replication is configured via settings, not here.
- `[KsqlKey(order?)]`: Mark a key property and (optionally) its position for composite keys.
  - Example: `[KsqlKey(0)] public string Broker { get; set; }`
- `[KsqlTimestamp]`: Mark the event time used by Avro/ksqlDB.
- `[KsqlDecimal(precision, scale)]`: Specify decimal precision/scale mapped to Avro logical type.
  - Example: `[KsqlDecimal(18, 4)] public decimal Price { get; set; }`
- `[KsqlIgnore]`: Exclude a property from schema/message (e.g., computed or transient state).
- `[KsqlTable]`: Indicate the entity is materialized as a TABLE (default mapping is STREAM).

**Minimal example**
```csharp
[KsqlTopic("basic-produce-consume")]
public class BasicMessage
{
  [KsqlKey] public int Id { get; set; }
  [KsqlTimestamp] public DateTime CreatedAt { get; set; }
  public string Text { get; set; } = string.Empty;
}
```

**References**
- API reference: [API-Reference](API-Reference)
- Decimal constraints: [Constraints-Decimal](Constraints-Decimal)

**Sample paths**
- Attribute examples: `/examples/schema-attributes/Program.cs`
- Basic produce/consume: `/examples/basic-produce-consume/Program.cs`
- Hello World (POCO + produce/consume): `/examples/hello-world/Program.cs`
