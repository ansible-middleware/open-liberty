# middleware_automation.open_liberty.reactive_messaging_config

Configure [MicroProfile Reactive Messaging](https://openliberty.io/guides/microprofile-reactive-messaging.html)
on Open Liberty with the Kafka connector. Writes
`configDropins/overrides/reactive_messaging_config.xml` with the
`mpReactiveMessaging` and `mpReactiveStreams` features and the
`mp.messaging.*` MicroProfile Config properties, as server.xml `<variable>` elements,
that connect application channels (`@Incoming` / `@Outgoing`) to Kafka topics.

This role does not provision Kafka and does not deploy the application. Use
[`app_deploy`](../app_deploy/README.md) for the application. To install a Kafka
cluster with Ansible, see the middleware
[Kafka / AMQ Streams](https://collections.ansiblemiddleware.com/) collections;
this role only wires Liberty channel properties to an existing broker list.

## Requirements

- Ansible >= 2.16
- Open Liberty installed and running, `become: true`
- A reachable Kafka cluster (`openliberty_reactive_messaging_bootstrap_servers`)

## Security behaviour

- Property keys containing `password`, `secret` or `jaas` must hold a `${variable}`
  reference or an `{aes}`/`{hash}` value. Plaintext is rejected unless
  `openliberty_reactive_messaging_require_encoded_passwords: false`.
  Supply `${KAFKA_...}` values through `openliberty_service_env_vars`
  (see [`systemd`](../systemd/README.md)), kept in Ansible Vault.
- Channel names, topics, connector and property keys are restricted to letters,
  digits, `_`, `.` and `-`; all values are XML-escaped.
- For TLS/SASL to the brokers, set `security.protocol` and `ssl.truststore.*` in
  `openliberty_reactive_messaging_connector_properties`.
- Missing features are installed with `featureUtility` unless
  `openliberty_reactive_messaging_install_features` is `false`.
- The rendering task uses `no_log`.

## Role Variables

| Variable | Description | Default |
|:---------|:------------|:--------|
| `openliberty_reactive_messaging_bootstrap_servers` | Kafka `host:port[,host:port]` (required when a channel uses the connector) | `""` |
| `openliberty_reactive_messaging_connector` | Connector name | `liberty-kafka` |
| `openliberty_reactive_messaging_connector_properties` | Connector-wide Kafka properties | `{}` |
| `openliberty_reactive_messaging_channels` | Channels: `name`, `direction` (`incoming`/`outgoing`), optional `connector`, `topic`, `properties`; each `(name, direction)` pair must be unique | `[]` |
| `openliberty_reactive_messaging_feature` / `_streams_feature` | Features to enable | `mpReactiveMessaging-3.0` / `mpReactiveStreams-3.0` |
| `openliberty_reactive_messaging_extra_features` | Additional features, e.g. `mpHealth-4.0` | `[]` |
| `openliberty_reactive_messaging_install_features` | Run `featureUtility installFeature` | `true` |
| `openliberty_reactive_messaging_require_encoded_passwords` | Reject plaintext secret properties | `true` |

## Example Playbook

Channels for the producer and consumer in the
[Reactive Messaging guide](https://openliberty.io/guides/microprofile-reactive-messaging.html):

```yaml
- name: Configure Reactive Messaging
  hosts: liberty_servers
  vars:
    openliberty_service_env_vars:
      - { key: KAFKA_TRUSTSTORE_PASSWORD, value: "{{ vault_kafka_truststore_password }}" }
    openliberty_reactive_messaging_bootstrap_servers: "kafka1.example.com:9093,kafka2.example.com:9093"
    openliberty_reactive_messaging_connector_properties:
      security.protocol: SSL
      ssl.truststore.location: "${server.config.dir}/resources/security/kafka-trust.p12"
      ssl.truststore.password: "${KAFKA_TRUSTSTORE_PASSWORD}"
    openliberty_reactive_messaging_channels:
      - name: systemLoad
        direction: outgoing
        topic: system.load
        properties:
          key.serializer: org.apache.kafka.common.serialization.StringSerializer
          value.serializer: 'io.openliberty.guides.models.SystemLoad$SystemLoadSerializer'
      - name: systemLoad
        direction: incoming
        topic: system.load
        properties:
          group.id: system-load-status
          auto.offset.reset: latest
          key.deserializer: org.apache.kafka.common.serialization.StringDeserializer
          value.deserializer: 'io.openliberty.guides.models.SystemLoad$SystemLoadDeserializer'
  roles:
    - role: middleware_automation.open_liberty.reactive_messaging_config
```

## License

GPL-2.0-only
