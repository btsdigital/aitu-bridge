# @btsd/aitu-bridge

## 0.13.1

### Patch Changes

- c8700d1: Fix `getExchangeCode`: invoke the backend method as `GetExchangeCode` (was `getExchangeCode`, which failed with "invokePermission method not found")

## 0.13.0

### Minor Changes

- 7bdb40b: New private GetExchangeCode method

## 0.12.0

### Minor Changes

- 5b2071f: Add getEmail bridge method

## 0.11.0

### Minor Changes

- db52b1c: Add optional `timestamp` field to signed invoke responses: `GetMeResponse`, `GetPhoneResponse` and `GetContactsResponse`

## 0.10.0

### Minor Changes

- a16d055: add getDeviceContacts method

## 0.9.0

### Minor Changes

- 103522a: Added workspace_id field to GetMe response

## 0.8.3

### Patch Changes

- 6b57389: Docs: minor README update

## 0.8.2

### Patch Changes

- 9e9855a: Switch publishing to OIDC trusted publishing

## 0.8.1

### Patch Changes

- ac9bcc4: Fixed isSupported method for Сhrome on iOS

## 0.8.0

### Minor Changes

- [#67](https://github.com/btsdigital/aitu-bridge/pull/67) [`4c0a975`](https://github.com/btsdigital/aitu-bridge/commit/4c0a9750ac745230062e70a2c4b0364fe3df405c) Thanks [@madibts](https://github.com/madibts)! - Added the openUserProfile method

- [#70](https://github.com/btsdigital/aitu-bridge/pull/70) [`60bbed4`](https://github.com/btsdigital/aitu-bridge/commit/60bbed4fde4e53a92771e37002ea1d93d0872512) Thanks [@madibts](https://github.com/madibts)! - Changed ResponseType to SuccessResponse

- [#64](https://github.com/btsdigital/aitu-bridge/pull/64) [`09ee580`](https://github.com/btsdigital/aitu-bridge/commit/09ee58048414106a0c5b8b4c4341e874a16cec3d) Thanks [@madibts](https://github.com/madibts)! - Сhanged the parameter type for the setShakeHandler method

- [#67](https://github.com/btsdigital/aitu-bridge/pull/67) [`4c0a975`](https://github.com/btsdigital/aitu-bridge/commit/4c0a9750ac745230062e70a2c4b0364fe3df405c) Thanks [@madibts](https://github.com/madibts)! - Changed the return type of the vibrate method to SuccessResponse

- [#64](https://github.com/btsdigital/aitu-bridge/pull/64) [`09ee580`](https://github.com/btsdigital/aitu-bridge/commit/09ee58048414106a0c5b8b4c4341e874a16cec3d) Thanks [@madibts](https://github.com/madibts)! - Changed the type of the sub method

### Patch Changes

- [#67](https://github.com/btsdigital/aitu-bridge/pull/67) [`4c0a975`](https://github.com/btsdigital/aitu-bridge/commit/4c0a9750ac745230062e70a2c4b0364fe3df405c) Thanks [@madibts](https://github.com/madibts)! - Marked shareImage method as deprecated

- [#64](https://github.com/btsdigital/aitu-bridge/pull/64) [`09ee580`](https://github.com/btsdigital/aitu-bridge/commit/09ee58048414106a0c5b8b4c4341e874a16cec3d) Thanks [@madibts](https://github.com/madibts)! - Exported AituEventHandler type for sub method

- [#64](https://github.com/btsdigital/aitu-bridge/pull/64) [`09ee580`](https://github.com/btsdigital/aitu-bridge/commit/09ee58048414106a0c5b8b4c4341e874a16cec3d) Thanks [@madibts](https://github.com/madibts)! - Added TSDoc for UserStepsPerDay type

- [#67](https://github.com/btsdigital/aitu-bridge/pull/67) [`4c0a975`](https://github.com/btsdigital/aitu-bridge/commit/4c0a9750ac745230062e70a2c4b0364fe3df405c) Thanks [@madibts](https://github.com/madibts)! - Added exports for previously unexported types

- [#67](https://github.com/btsdigital/aitu-bridge/pull/67) [`4c0a975`](https://github.com/btsdigital/aitu-bridge/commit/4c0a9750ac745230062e70a2c4b0364fe3df405c) Thanks [@madibts](https://github.com/madibts)! - Added TSDoc for public API methods

- [#67](https://github.com/btsdigital/aitu-bridge/pull/67) [`4c0a975`](https://github.com/btsdigital/aitu-bridge/commit/4c0a9750ac745230062e70a2c4b0364fe3df405c) Thanks [@madibts](https://github.com/madibts)! - Added PermissionDeniedError and AppUrlDoesntMatchError types.

- [#64](https://github.com/btsdigital/aitu-bridge/pull/64) [`09ee580`](https://github.com/btsdigital/aitu-bridge/commit/09ee58048414106a0c5b8b4c4341e874a16cec3d) Thanks [@madibts](https://github.com/madibts)! - Excluded sourcemaps from the package
