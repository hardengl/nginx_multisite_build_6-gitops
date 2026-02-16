# Nginx Multisite Role

This Ansible role configures Nginx with multiple SSL-enabled subdomains.

## Requirements

- Ansible 2.9 or higher
- Ubuntu 18.04+ or CentOS/RHEL 7+

## Role Variables

```yaml
# Nginx site configurations
nginx_sites:
  test.cluster.local:
    document_root: /opt/server/test
    ssl_enabled: true
  ci.cluster.local:
    document_root: /opt/server/ci
    ssl_enabled: true
  status.cluster.local:
    document_root: /opt/server/status
    ssl_enabled: true

# SSL paths
nginx_ssl_certificate_path: /etc/ssl/certs
nginx_ssl_private_key_path: /etc/ssl/private

# Security settings
security_fail2ban_enabled: true
security_ufw_enabled: true
security_ssh_disable_root: true
security_ssh_password_auth: false
```

## Dependencies

None.

## Example Playbook

```yaml
---
- hosts: webservers
  roles:
    - role: nginx_multisite
      vars:
        nginx_sites:
          example.com:
            document_root: /var/www/example
            ssl_enabled: true
          blog.example.com:
            document_root: /var/www/blog
            ssl_enabled: true
```

## License

Apache-2.0

## Author Information

Originally created as a Chef cookbook, converted to Ansible role.