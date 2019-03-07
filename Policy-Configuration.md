Supported settings are documented in [schema-chrome.json](https://github.com/Authenticator-Extension/Authenticator/blob/release/schema-chrome.json). More information is available at the links below.
## [Firefox](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Native_manifests#Managed_storage_manifests)
Example:
```jsonc
{
  "name": "authenticator@mymindstorm",
  "description": "ignored",
  "type": "storage",
  "data":
  {
    // Your settings here
  }
}
```
## [Chrome](https://chromium.org/administrators/configuring-policy-for-extensions)

The format for Chrome policies is different per-platform, but a working config for Linux would look like this:
```jsonc
{
  "3rdparty": {
    "extensions": {
      "bhghoamapcdpbohphigoooaddinpkbai": {
        // Your settings here
      }
    }
  }
}
```