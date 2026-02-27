# Installation with XCP-NG and XO-Lite

1. Follow [installation steps](https://docs.xcp-ng.org/installation/install-xcp-ng/)
2. Setup ISO Storage

# Create ISO Storage locally

```
# as root
mkdir /var/isos
# default permissions are fine
xe sr-create host-uuid=<host UUID> type=file content-type=user name-label="Local File SR" device-config:location=/var/isos
```