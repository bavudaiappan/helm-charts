# helm-charts
Helm Charts for Containerized installs of Commvault Software 

For component images before 11.38, registration credentials are supplied through
environment variables. Images 11.38 and later receive credential files from a
read-only Secret volume at `/opt/<oem>/k8ssecrets`. The `initContainer` value
overrides this version-based choice; it no longer creates an init container or
copies credentials to persistent storage. Command Center certificate keys are
available only to Command Center.

Existing credentials previously copied to persistent volumes remain there after
upgrading. Remove those copies using your storage cleanup procedures and rotate
the affected credentials if appropriate.

Set `secret.user`, `secret.password`, `secret.authcode`, and `secret.sa_password`
in the config chart to create the shared `cvcreds` Secret. Component-level
credential values are stored in a separate Secret owned by that release and
override corresponding shared values. Alternatively, set `existingSecret` to
the name of a pre-created Secret in the config chart and each component, or set
`global.existingSecret` for all charts. The name is used as supplied, without
the chart's prefix or suffix. Use the `CV_SA_PWD`, `CV_COMMCELL_USER`,
`CV_COMMCELL_PWD`, and `CV_CSAUTH_CODE` keys as applicable.
Legacy images no longer import every key from the shared Secret; configure any
additional Secret-backed environment variables explicitly.

Helm stores supplied values in its release data; use an existing Secret to
avoid placing credentials in Helm values. Kubernetes Secret access and access
to running containers must also be restricted. After upgrading, rotate any
credentials previously exposed in workload objects.
