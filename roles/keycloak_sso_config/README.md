# middleware_automation.open_liberty.keycloak_sso_config

Configure single sign-on between Open Liberty and [Keycloak](https://www.keycloak.org/).
Writes `configDropins/overrides/keycloak_sso_config.xml` with:

- `<openidConnectClient>`: Liberty acts as an OpenID Connect relying party and
  redirects users to Keycloak to log in.
- `<mpJwt>` (optional): Liberty validates Keycloak access tokens
  (`Authorization: Bearer ...`) for MicroProfile JWT applications.
- `<authFilter>` (optional): limits OIDC authentication to selected URL patterns.

Reference: [Keycloak with Open Liberty](https://openliberty.io/blog/2024/07/31/keycloak-with-openliberty.html),
[openidConnectClient](https://openliberty.io/docs/latest/reference/config/openidConnectClient.html),
[mpJwt](https://openliberty.io/docs/latest/reference/config/mpJwt.html)

This role only configures **Liberty**. The Keycloak server, realm, client and
users are not created by it. Use the companion
[`middleware_automation.keycloak`](https://github.com/ansible-middleware/keycloak)
collection for that — see [Companion Keycloak collection](#companion-keycloak-collection)
and [Preparing Keycloak](#preparing-keycloak-example) below.

## Requirements

- Ansible >= 2.16
- Open Liberty installed and running, `become: true`
- A reachable Keycloak realm with a **confidential** client (Client authentication: On)
- HTTPS to Keycloak. Liberty must trust the Keycloak certificate: use
  [`ssl_config`](../ssl_config/README.md) with a truststore containing the Keycloak
  CA and set `openliberty_keycloak_ssl_ref`, or use a publicly trusted certificate.

## Companion Keycloak collection

Install and configure Keycloak with
[`middleware_automation.keycloak`](https://galaxy.ansible.com/ui/repo/published/middleware_automation/keycloak/)
([docs](https://collections.ansiblemiddleware.com/keycloak/latest/index.html),
[source](https://github.com/ansible-middleware/keycloak)). It is an **optional**
companion collection — not declared as a hard dependency of
`middleware_automation.open_liberty` — so install it when you need to provision
or administer Keycloak:

```bash
ansible-galaxy collection install middleware_automation.keycloak
# controller Python deps used by the Keycloak roles/modules:
pip install netaddr lxml
```

Or add it next to this collection in a `requirements.yml`:

```yaml
---
collections:
  - name: middleware_automation.open_liberty
  - name: middleware_automation.keycloak   # optional; Keycloak install + Admin API
```

> **Red Hat customers:** install the certified collections
> [`redhat.rhbk`](https://console.redhat.com/ansible/automation-hub) (Red Hat Build of
> Keycloak) or [`redhat.sso`](https://console.redhat.com/ansible/automation-hub)
> (legacy Red Hat Single Sign-On) from Automation Hub instead of the community
> `middleware_automation.keycloak` collection. The role and module names are the
> same; swap the collection prefix in the examples below.

### What that collection provides

| Kind | Name | Use for Liberty SSO |
|:-----|:-----|:--------------------|
| Role | [`keycloak_quarkus`](https://collections.ansiblemiddleware.com/keycloak/latest/roles/keycloak_quarkus.html) | Install Keycloak >= 17 (Quarkus). Preferred for new deployments. |
| Role | [`keycloak`](https://collections.ansiblemiddleware.com/keycloak/latest/roles/keycloak.html) | Install legacy WildFly-based Keycloak (<= 19). |
| Role | [`keycloak_realm`](https://collections.ansiblemiddleware.com/keycloak/latest/roles/keycloak_realm.html) | Create/update a realm with clients, users and federation in one role. |
| Module | [`keycloak_realm`](https://collections.ansiblemiddleware.com/keycloak/latest/plugins/keycloak_realm.html) | Create the realm used by `openliberty_keycloak_realm`. |
| Module | [`keycloak_client`](https://collections.ansiblemiddleware.com/keycloak/latest/plugins/keycloak_client.html) | Create the confidential OIDC client (`openliberty_keycloak_client_id`). |
| Module | [`keycloak_clientsecret_info`](https://collections.ansiblemiddleware.com/keycloak/latest/plugins/keycloak_clientsecret_info.html) | Read the client secret to encode for Liberty. |
| Module | [`keycloak_group`](https://collections.ansiblemiddleware.com/keycloak/latest/plugins/keycloak_group.html) / [`keycloak_user`](https://collections.ansiblemiddleware.com/keycloak/latest/plugins/keycloak_user.html) | Groups and users that map to Liberty roles via the `groups` claim. |
| Module | [`keycloak_client_scope`](https://collections.ansiblemiddleware.com/keycloak/latest/plugins/keycloak_client_scope.html) | Client scopes / protocol mappers (replaces `community.general.keycloak_clientscope`). |

The Keycloak collection ships the Admin REST API modules formerly used from
`community.general`. Prefer the `middleware_automation.keycloak.*` (or
`redhat.rhbk.*` / `redhat.sso.*`) FQCNs; the `community.general.keycloak_*`
modules are deprecated for this workflow.

### URL and context-path alignment

| Keycloak install | `auth_keycloak_url` / `openliberty_keycloak_url` | `openliberty_keycloak_context_path` |
|:-----------------|:--------------------------------------------------|:------------------------------------|
| Quarkus (`keycloak_quarkus`, Keycloak >= 17) | `https://keycloak.example.com:8443` (no `/auth`) | `""` (default) |
| Legacy WildFly (`keycloak` role) | `https://keycloak.example.com:8443` | `/auth` |

When calling Admin API modules against Quarkus Keycloak, set `auth_keycloak_url`
to the server root **without** `/auth`. For WildFly-based installs, either append
`/auth` to the URL or set the module/role `keycloak_context` / this role's
`openliberty_keycloak_context_path` to `/auth`.

### Suggested end-to-end flow

1. Install Keycloak with `middleware_automation.keycloak.keycloak_quarkus`
   (see that collection's
   [`playbooks/keycloak_quarkus.yml`](https://github.com/ansible-middleware/keycloak/blob/main/playbooks/keycloak_quarkus.yml)).
2. Create the realm, confidential client, group mapper and test user
   (modules below, the `keycloak_realm` role, or
   [`playbooks/prepare_keycloak_sso.yml`](../../playbooks/prepare_keycloak_sso.yml)
   in this collection).
3. Encode the client secret with Liberty's `securityUtility encode --encoding=aes`
   and store the `{aes}...` value in Ansible Vault.
4. Trust the Keycloak CA in Liberty (`ssl_config`) when using a private CA.
5. Run this role (or [`playbooks/keycloak_sso.yml`](../../playbooks/keycloak_sso.yml)).

## Security behaviour

- The client secret must be `{aes}`/`{hash}` encoded (`securityUtility encode`) or a
  `${variable}` reference; plaintext is rejected unless
  `openliberty_keycloak_require_encoded_passwords: false`.
- The discovery URL must use `https://` unless `openliberty_keycloak_allow_insecure_http: true`
  (development only).
- Missing features are installed with `featureUtility` unless
  `openliberty_keycloak_install_features` is `false`.
- The rendering task uses `no_log`.

## Role Variables

| Variable | Description | Default |
|:---------|:------------|:--------|
| `openliberty_keycloak_url` | Keycloak base URL, e.g. `https://keycloak.example.com:8443` | `""` |
| `openliberty_keycloak_context_path` | `""` for Keycloak >= 17 (Quarkus); `/auth` for legacy releases | `""` |
| `openliberty_keycloak_realm` | Realm name | `""` |
| `openliberty_keycloak_discovery_url` | Override for the OIDC discovery URL | `""` (derived from url + realm) |
| `openliberty_keycloak_client_id` | Keycloak client ID (required) | `""` |
| `openliberty_keycloak_client_secret` | Encoded client secret (required) | `""` |
| `openliberty_keycloak_oidc_id` | `<openidConnectClient id>`; also the redirect path `/oidcclient/redirect/<id>` | `keycloak` |
| `openliberty_keycloak_scope` | Requested scopes | `openid profile email` |
| `openliberty_keycloak_signature_algorithm` | ID/access token signature algorithm | `RS256` |
| `openliberty_keycloak_token_endpoint_auth_method` | `basic` or `post` | `basic` |
| `openliberty_keycloak_user_identifier` / `_group_identifier` | Claims used for the user and groups | `preferred_username` / `groups` |
| `openliberty_keycloak_map_identity_to_registry_user` | Map the identity to a Liberty registry user | `false` |
| `openliberty_keycloak_inbound_propagation` | `none`, `supported` or `required` bearer tokens | `none` |
| `openliberty_keycloak_redirect_to_rp_host_and_port` | Public `https://host:port` when behind a proxy | `""` |
| `openliberty_keycloak_ssl_ref` | `<ssl>` id used to call Keycloak | `""` (server default) |
| `openliberty_keycloak_auth_filter_url_patterns` | URL patterns that require OIDC login | `[]` (all requests) |
| `openliberty_keycloak_auth_filter_match_type` | `contains`, `equals` or `notContain` | `contains` |
| `openliberty_keycloak_mpjwt_enabled` | Also configure `<mpJwt>` | `false` |
| `openliberty_keycloak_mpjwt_id` / `_audiences` | mpJwt id / expected `aud` claims | `keycloak-mpjwt` / `[]` |
| `openliberty_keycloak_mpjwt_user_name_attribute` / `_group_name_attribute` | MP-JWT claims for user and groups | `preferred_username` / `groups` |
| `openliberty_keycloak_feature` / `_mpjwt_feature` | Features to enable | `openidConnectClient-1.0` / `mpJwt-2.1` |
| `openliberty_keycloak_install_features` | Run `featureUtility installFeature` | `true` |
| `openliberty_keycloak_allow_insecure_http` | Allow `http://` Keycloak (development only) | `false` |
| `openliberty_keycloak_require_encoded_passwords` | Reject a plaintext client secret | `true` |

## Preparing Keycloak (example)

The playbook below assumes Keycloak is already installed (for example with
`keycloak_quarkus`). It creates a realm, a `liberty-admins` group, a user and a
confidential OIDC client with a `groups` claim mapper, then configures Liberty.
A copy you can run directly lives in
[`playbooks/prepare_keycloak_sso.yml`](../../playbooks/prepare_keycloak_sso.yml).

Shared Admin API credentials can be set once with `module_defaults` for the
`middleware_automation.keycloak.keycloak` module group:

```yaml
---
# Step 0 (optional): install Keycloak itself on keycloak hosts.
# ansible-playbook -i inventory playbooks/keycloak_quarkus.yml \
#   -e keycloak_quarkus_bootstrap_admin_password=...
# (from the middleware_automation.keycloak collection)

# Step 1: create the Keycloak objects (runs against the Keycloak admin API).
- name: Prepare Keycloak realm, client and user
  hosts: localhost
  connection: local
  gather_facts: false
  vars:
    kc_url: "https://keycloak.example.com:8443"
    kc_realm: liberty
    kc_client_id: liberty-app
    liberty_public_url: "https://liberty1.example.com:9443"
    # Must match openliberty_keycloak_oidc_id (default: keycloak).
    liberty_oidc_id: keycloak
  module_defaults:
    group/middleware_automation.keycloak.keycloak:
      auth_keycloak_url: "{{ kc_url }}"
      auth_realm: master
      auth_username: "{{ vault_keycloak_admin_user }}"
      auth_password: "{{ vault_keycloak_admin_password }}"
      # Set false only when Keycloak presents a private CA you have not imported
      # on the controller.
      validate_certs: true
  tasks:
    - name: Create the realm
      middleware_automation.keycloak.keycloak_realm:
        realm: "{{ kc_realm }}"
        enabled: true
        state: present

    - name: Create a group that maps to a Liberty role
      middleware_automation.keycloak.keycloak_group:
        realm: "{{ kc_realm }}"
        name: liberty-admins
        state: present

    - name: Create a user
      middleware_automation.keycloak.keycloak_user:
        realm: "{{ kc_realm }}"
        username: jdoe
        email: jdoe@example.com
        first_name: Jane
        last_name: Doe
        enabled: true
        email_verified: true
        credentials:
          - type: password
            value: "{{ vault_keycloak_user_password }}"
            temporary: false
        groups:
          - name: liberty-admins
            state: present
        state: present
      no_log: true

    - name: Create the confidential OIDC client for Liberty
      middleware_automation.keycloak.keycloak_client:
        realm: "{{ kc_realm }}"
        client_id: "{{ kc_client_id }}"
        name: Liberty application
        enabled: true
        protocol: openid-connect
        public_client: false
        client_authenticator_type: client-secret
        secret: "{{ vault_keycloak_client_secret }}"
        standard_flow_enabled: true
        direct_access_grants_enabled: false
        # Redirect path is /oidcclient/redirect/<openliberty_keycloak_oidc_id>
        redirect_uris:
          - "{{ liberty_public_url }}/oidcclient/redirect/{{ liberty_oidc_id }}"
        web_origins:
          - "{{ liberty_public_url }}"
        # Put the user's groups into the tokens as the "groups" claim.
        protocol_mappers:
          - name: groups
            protocol: openid-connect
            protocolMapper: oidc-group-membership-mapper
            config:
              claim.name: groups
              full.path: "false"
              id.token.claim: "true"
              access.token.claim: "true"
              userinfo.token.claim: "true"
        state: present
      no_log: true
```

If Keycloak should generate the secret instead, omit `secret:` on `keycloak_client` and read it back with
[`keycloak_clientsecret_info`](https://collections.ansiblemiddleware.com/keycloak/latest/plugins/keycloak_clientsecret_info.html),
then encode that value for Liberty.

```yaml
# Step 2: configure Liberty to use that client.
# Prerequisites: HTTPS / truststore already applied (playbooks/configure_server.yml
# or ssl_config + port_config). The client secret must be encoded once and stored
# in Ansible Vault:
#   <wlp>/bin/securityUtility encode --encoding=aes     # prompts for the secret
# Use the resulting {aes}... value as vault_liberty_oidc_client_secret.
- name: Configure Open Liberty for Keycloak SSO
  hosts: liberty_servers
  vars:
    openliberty_keycloak_url: "https://keycloak.example.com:8443"
    openliberty_keycloak_realm: liberty
    openliberty_keycloak_client_id: liberty-app
    openliberty_keycloak_client_secret: "{{ vault_liberty_oidc_client_secret }}"   # {aes}...
    openliberty_keycloak_oidc_id: keycloak
    # Trust the Keycloak CA (truststore configured with ssl_config).
    # openliberty_keycloak_ssl_ref: defaultSSLConfig
    openliberty_keycloak_redirect_to_rp_host_and_port: "https://liberty1.example.com:9443"
    openliberty_keycloak_auth_filter_url_patterns:
      - /app
  roles:
    - role: middleware_automation.open_liberty.keycloak_sso_config
```

### Keycloak client checklist

Before running this role, confirm the Keycloak client has:

1. **Client authentication: On** (confidential client) and a client secret.
2. **Valid redirect URI** exactly matching
   `https://<liberty-public-host>:<https_port>/oidcclient/redirect/<openliberty_keycloak_oidc_id>`
   (default id is `keycloak`).
3. **Web origin** covering the Liberty public URL (or `+` during development).
4. A **Group Membership** protocol mapper emitting the `groups` claim when you
   rely on `openliberty_keycloak_group_identifier: groups`.
5. Standard authorization code flow enabled (`standard_flow_enabled: true`).

Verify:

1. The discovery document is reachable from the Liberty host:
   `curl https://keycloak.example.com:8443/realms/liberty/.well-known/openid-configuration`
2. After the restart, requests to a protected URL such as `/app` redirect to the
   Keycloak login page. After login, Keycloak redirects back to
   `/oidcclient/redirect/keycloak`.
3. The application must declare a security constraint (for example in `web.xml`
   or with `@ServletSecurity`) for the URL to be protected.
4. To authorise users, map the `groups` claim to application roles with a
   `<application-bnd>` / `<security-role>` entry in the application's configuration
   (see the [`app_deploy`](../app_deploy/README.md) role). Set
   `openliberty_keycloak_group_identifier` to the claim name used by your mapper.

### Validating bearer tokens (MP-JWT)

For REST services called with an access token, enable `mpJwt`:

```yaml
    openliberty_keycloak_mpjwt_enabled: true
    openliberty_keycloak_mpjwt_audiences: [account]   # "aud" claim of the Keycloak token
```

Liberty then validates the token signature against
`<keycloak>/realms/<realm>/protocol/openid-connect/certs` and checks the issuer
`<keycloak>/realms/<realm>`.

## License

GPL-2.0-only
