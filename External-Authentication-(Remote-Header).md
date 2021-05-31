This guide explains how to use this role to deploy Remote Header authentication for Nautobot.

## Configuration

Remote Header authentication is enabled by defining `nautobot_remote_auth`. Two keys are available: `auto_create_user` and `header`. Reference the [official documentation](https://nautobot.readthedocs.io/en/latest/configuration/authentication/remote/) for more details. Note that `AUTHENTICATION_BACKENDS` is configured automatically when `nautobot_remote_auth` is defined.

See the example below for information on how to configure.

### Example
```
nautobot_remote_auth:
  auto_create_user: yes          # default no
  header: 'HTTP_X_REMOTE_USER'   # default if undefined: 'HTTP_REMOTE_USER'
```

### Additional related variables

[**EXTERNAL_AUTH_DEFAULT_GROUPS**](https://nautobot.readthedocs.io/en/latest/configuration/optional-settings/#external_auth_default_groups)

`nautobot_external_auth_default_groups: []`

```
# Example

nautobot_external_auth_default_groups:
  - external_group_1
  - external_group_2
```

[**EXTERNAL_AUTH_DEFAULT_PERMISSIONS**](https://nautobot.readthedocs.io/en/latest/configuration/optional-settings/#external_auth_default_permissions)

`nautobot_external_auth_default_permissions: {}`

```
# Example

nautobot_external_auth_default_permissions:
  dcim.add_device: 
    site__name__in: 
      - HQ
  dcim.view_device:
    site__name__in:  
      - HQ
  dcim.view_devicerole: null
  dcim.view_devicetype: null
  extras.view_status: null
  dcim.view_site: 
    name__in:  
      - HQ
  dcim.view_manufacturer: null
  dcim.view_region: null
  dcim.view_rack: null
  dcim.view_rackgroup: null
  dcim.view_platform: null
  virtualization.view_cluster: null
  virtualization.view_clustergroup: null
  tenancy.view_tenant: null
  tenancy.view_tenantgroup: null
```

## Proxy configuration

Sample Caddy configuration for testing:

```
caddy_config: |
  :8080 {
    route /static* {
      uri strip_prefix /static
      root * {{ nautobot_root }}/static
      file_server
    }

    reverse_proxy http://127.0.0.1:8001 {
      header_up Remote-User testuser
    }
  }
```