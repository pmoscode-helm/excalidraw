# excalidraw Helm Chart
![Version: 0.18.2](https://img.shields.io/badge/Version-0.18.2-informational?style=flat-square)
[![Artifact Hub](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/excalidraw)](https://artifacthub.io/packages/search?repo=excalidraw)

From https://github.com/excalidraw/excalidraw:
> An open source virtual hand-drawn style whiteboard. Collaborative and end-to-end encrypted.

## Get Repo Info

    helm repo add my-excalidraw https://pmoscode-helm.github.io/excalidraw/
    helm repo update

## Install chart

> [!CAUTION]
>
> !!! BREAKING CHANGE !!!
>
> Since version 0.18.0, I updated the excalidraw image to my own wrapper. With that you can replace the hard coded Collab server URL.
> I also included the collab server Excalidraw is providing in their GH Repo. This collab server is rudimentary updated by me.
> With this changes, the values.yaml has changed too.
>The version follows the version from Excalidraw's one.
>
> !!!!!!!!!!!!!!!!!!!!!!!

    helm install [RELEASE_NAME] my-excalidraw/excalidraw

The command deploys excalidraw on the Kubernetes cluster in the default configuration.

See configuration below.

See [helm install](https://helm.sh/docs/helm/helm_install/) for command documentation.

## Share links on-premise

By default, "Export → Shareable link" uploads the (encrypted) scene to `json.excalidraw.com`.
To keep share links in your cluster, enable the [storage server](https://github.com/pmoscode-helm/excalidraw-storage-server-docker):

```yaml
storageServer:
  enabled: true
excalidraw:
  ingress:
    enabled: true
    host: excalidraw.example.com
    annotations:
      # ingress-nginx allows only 1m request bodies by default
      nginx.ingress.kubernetes.io/proxy-body-size: 10m
```

With ingress enabled, the storage server is served at `/api/v2/` (scenes) and `/v0/b/` (images) on the Excalidraw host,
and the app is configured for it automatically. Images of collaboration rooms are stored there too (`storageServer.allowRoomFiles`).
Without ingress, set `excalidraw.customBackendV2URL` and `excalidraw.customFirebaseStorageHost` to where the storage server is reachable.

Collaboration rooms are stored there as well (`storageServer.persistRooms`, at `/api/v2/rooms/`). Without it, the app would
store them in Firestore, which is not reachable on-premise: a room would lose its drawing as soon as everyone left.
Rooms that were neither saved nor opened for 30 days are deleted with their images (`storageServer.retention.roomsDays`).
Without ingress, set `excalidraw.customRoomStorageURL`. The storage server must run as a single replica, which the chart does.

Nothing is deleted by default. To keep the volume from filling up, set a retention and a storage limit:

```yaml
storageServer:
  enabled: true
  retention:
    days: 90          # links not opened for 90 days expire (opening a link postpones it)
    roomsDays: 30     # collaboration rooms not saved or opened for 30 days (default)
  maxStorageBytes: 966367641  # ~0.9 GiB, a bit below persistence.size (1Gi)
```

Uploads need no login, so anyone who can reach Excalidraw can store data. Limit requests on the ingress if needed
(e.g. `nginx.ingress.kubernetes.io/limit-rps`), or restrict access to your network.

> [!NOTE]
> Images are uploaded with the Firebase Storage SDK, which always uses HTTPS. Serve Excalidraw via HTTPS
> (TLS on the ingress or in front of it), otherwise share links only work for drawings without images.

## Uninstall Chart

    helm uninstall [RELEASE_NAME]

This removes all the Kubernetes components associated with the chart and deletes the release.

See [helm uninstall](https://helm.sh/docs/helm/helm_uninstall/) for command documentation.

## Upgrading Chart

    helm upgrade [RELEASE_NAME] [CHART] --install

See [helm upgrade](https://helm.sh/docs/helm/helm_upgrade/) for command documentation.

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| affinity | object | `{}` |  |
| collabServer.enabled | bool | `false` |  |
| collabServer.image.pullPolicy | string | `"IfNotPresent"` |  |
| collabServer.image.repository | string | `"pmoscode/excalidraw-collab-server"` |  |
| collabServer.image.tag | string | `"1.2.1"` |  |
| collabServer.podAnnotations | object | `{}` |  |
| collabServer.podSecurityContext | object | `{}` |  |
| collabServer.resources | object | `{}` |  |
| collabServer.securityContext | object | `{}` |  |
| collabServer.service.port | int | `3002` |  |
| collabServer.service.type | string | `"ClusterIP"` |  |
| excalidraw.customBackendV2URL | string | `""` | Custom share link storage URL. Empty keeps json.excalidraw.com. Ignored if storageServer and ingress are enabled: then "/api/v2/" on the ingress host is used. |
| excalidraw.customCollabServerURL | string | `"http://localhost:3002"` |  |
| excalidraw.customFirebaseStorageHost | string | `""` | Custom file storage host (host[:port], always HTTPS). Empty keeps Firebase Storage. Ignored if storageServer and ingress are enabled: then the ingress host is used. |
| excalidraw.customRoomStorageURL | string | `""` | Custom URL for the scenes of collaboration rooms (storage server, e.g. "https://excalidraw.example.com/api/v2/rooms/"). Empty keeps Firestore. Ignored if storageServer and ingress are enabled: then "/api/v2/rooms/" on the ingress host is used (see storageServer.persistRooms). |
| excalidraw.hardCodedBackendV2URL | string | `"https://json.excalidraw.com/api/v2/"` | Share link storage URL hard coded in the Excalidraw bundle |
| excalidraw.hardCodedCollabServerURL | string | `"https://oss-collab.excalidraw.com"` |  |
| excalidraw.hardCodedFirebaseStorageHost | string | `"firebasestorage.googleapis.com"` | File storage host hard coded in the Excalidraw bundle (images in share links and rooms) |
| excalidraw.image.pullPolicy | string | `"IfNotPresent"` |  |
| excalidraw.image.repository | string | `"pmoscode/excalidraw"` |  |
| excalidraw.image.tag | string | `""` |  |
| excalidraw.ingress.annotations | object | `{}` |  |
| excalidraw.ingress.className | string | `""` |  |
| excalidraw.ingress.enabled | bool | `false` |  |
| excalidraw.ingress.host | string | `"chart-example.local"` |  |
| excalidraw.ingress.path | string | `"/"` |  |
| excalidraw.ingress.tls | object | `{}` |  |
| excalidraw.ingress.type | string | `"ImplementationSpecific"` |  |
| excalidraw.podAnnotations | object | `{}` |  |
| excalidraw.podSecurityContext | object | `{}` |  |
| excalidraw.resources | object | `{}` |  |
| excalidraw.securityContext | object | `{}` |  |
| excalidraw.service.port | int | `80` |  |
| excalidraw.service.type | string | `"ClusterIP"` |  |
| fullnameOverride | string | `""` |  |
| imagePullSecrets | list | `[]` |  |
| nameOverride | string | `""` |  |
| nodeSelector | object | `{}` |  |
| serviceAccount.annotations | object | `{}` |  |
| serviceAccount.create | bool | `true` |  |
| serviceAccount.name | string | `""` |  |
| storageServer.allowRoomFiles | bool | `true` | Also store images of collaboration rooms |
| storageServer.corsOrigin | string | `"*"` | Access-Control-Allow-Origin header. Not needed with ingress (same origin); empty disables it. |
| storageServer.enabled | bool | `false` | Deploys the storage server. With ingress enabled, it is served at /api/v2/ (scenes) and /v0/b/ (images) on the Excalidraw host. |
| storageServer.image.pullPolicy | string | `"IfNotPresent"` |  |
| storageServer.image.repository | string | `"pmoscode/excalidraw-storage-server"` |  |
| storageServer.image.tag | string | `"1.2.0"` |  |
| storageServer.maxFileUploadBytes | int | `5242880` | Maximum size of one image upload in bytes (Excalidraw limits images to 4 MiB) |
| storageServer.maxStorageBytes | int | `0` | Refuse new uploads when all stored data reaches this size in bytes (soft limit, set it below persistence.size). 0 means no limit. |
| storageServer.maxUploadBytes | int | `10485760` | Maximum size of one shared scene in bytes |
| storageServer.persistRooms | bool | `true` | Store collaboration rooms, so a room keeps its drawing after everyone left (instead of Firestore, which is not reachable on-premise). The app uses it automatically if ingress is enabled. |
| storageServer.persistence.accessMode | string | `"ReadWriteOnce"` |  |
| storageServer.persistence.enabled | bool | `true` | Store shared scenes on a PVC. If false, an emptyDir is used and share links are lost on pod restart. |
| storageServer.persistence.existingClaim | string | `""` | Use an existing PVC instead of creating one |
| storageServer.persistence.keep | bool | `true` | Keep the PVC on helm uninstall |
| storageServer.persistence.size | string | `"1Gi"` |  |
| storageServer.persistence.storageClass | string | `""` |  |
| storageServer.podAnnotations | object | `{}` |  |
| storageServer.podSecurityContext.fsGroup | int | `65532` | The image runs as user 65532; fsGroup makes the volume writable |
| storageServer.podSecurityContext.runAsNonRoot | bool | `true` |  |
| storageServer.podSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` |  |
| storageServer.resources | object | `{}` |  |
| storageServer.retention.cleanupInterval | string | `"1h"` | How often expired data is deleted (Go duration, at least 1m) |
| storageServer.retention.days | int | `0` | Delete share links (scene and images) that were neither created nor opened for this many days. 0 keeps them forever. |
| storageServer.retention.roomFilesDays | int | `0` | Delete images of collaboration rooms without a stored drawing this many days after their upload. 0 keeps them forever. |
| storageServer.retention.roomsDays | int | `30` | Delete collaboration rooms (drawing and images) that were neither saved nor opened for this many days. 0 keeps them forever. |
| storageServer.securityContext.allowPrivilegeEscalation | bool | `false` |  |
| storageServer.securityContext.capabilities.drop[0] | string | `"ALL"` |  |
| storageServer.securityContext.readOnlyRootFilesystem | bool | `true` |  |
| storageServer.service.port | int | `8080` |  |
| storageServer.service.type | string | `"ClusterIP"` |  |
| tolerations | list | `[]` |  |

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| pmoscode | <info@pmoscode.de> | <https://pmoscode.de> |
