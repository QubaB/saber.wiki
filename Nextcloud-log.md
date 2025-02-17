Nextcloud log uses the following syntax
After timestamp `yyyy-MM-dd kk:mm` follows:

```
      case NextcloudLogMessageType.queuedDownload:
        text = "↓: Q " + localFile;
      case NextcloudLogMessageType.successDownload:
        text = "↓: ✓ " + localFile;
      case NextcloudLogMessageType.errorDownload:
        text = "↓: ❌ " + localFile + " from " + remoteFile+" Error:"+textError;
      case NextcloudLogMessageType.successUpload:
        text = "↑: ✓ " + localFile;
      case NextcloudLogMessageType.queuedUpload:
        text = "↑: Q " + localFile;
      case NextcloudLogMessageType.errorUpload:
        text = "↑: ❌ " + localFile + " to " + remoteFile+" Error:"+textError;
      case NextcloudLogMessageType.info:
        text = textError;
```