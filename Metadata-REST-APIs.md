# YRAL Metadata REST APIs

## Endpoint

Production: `https://yral-metadata.fly.dev`

## Keywords

### `user_principal`

The principal of the user

### `user_canister_id`

The Principal of the Individual User Canister of the user

### `<Yral Signature>`

JSON encoded signature from https://github.com/yral-dapp/yral-identity-ts/pkgs/npm/identity


## APIs

### Get User Metadata

```http
GET /metadata/:user_principal
```

Return type

If metadata exists:

```jsonc
{
  "Ok": {
    "user_canister_id": "/*Principal, as a string*/",
    "user_name": "" // empty string
  }
}
```

If metadata does not exist:

```json
{
  "Ok": null
}
```

### Set user metadata

```http
POST /metadata/:user_principal

{
  "metadata": {
    "user_canister_id": "/* Principal, as text*/",
    "user_name": ""
  },
  "signature": {/* Very Large JSON object*/}
}
```

The following message must be signed from `@yral-dapp/identity`
```ts
const msg = new Messsage()
  .withMethodName("set_user_metadata")
  .withArgs([IDL.Principal, IDL.Text], [/* User canister ID */, ""])
```

### Update Session as Registered.

```http
POST /update_session_as_registered/:canister_id
authorization: Bearer <Access Token>
{}
```
Access Token: https://github.com/dolr-ai/yral-auth-v2/wiki#access-token-claims


