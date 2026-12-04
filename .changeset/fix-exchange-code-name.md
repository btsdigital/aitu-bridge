---
'@btsd/aitu-bridge': patch
---

Fix `getExchangeCode`: invoke the backend method as `GetExchangeCode` (was `getExchangeCode`, which failed with "invokePermission method not found")
