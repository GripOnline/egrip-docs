# Using the e-Grip API

This guide describes how to open, authenticate to and call the REST API of an e-Grip 4 site, and how access is
managed. For how the API works inside the platform, and how to add one, see
[developer's guide 12](developers-guide/api.md).

The API is modular. Which endpoints and scopes exist depends on the installed API plugins:

| Plugin | API | Contents |
|---|---|---|
| `grip/egrip-plugin-vwm-api` | `vwm` | the signed-in user (`GET /api/modules/vwm/v1/me`); also provides the `/api/modules` URL itself |
| `grip/egrip-plugin-cms-api` | `cms` | pages, sections, media, forms, taxonomy, websites and other CMS content |
| `grip/egrip-plugin-ml-api` | `ml` | mailings, mailing lists, schedules, sent mailings and templates |

Endpoints for managing users and groups do not exist yet.

## 1. API documentation

| URL | Contents |
|---|---|
| `/api/modules/swagger.html` | interactive documentation (Swagger UI) of all APIs |
| `/api/modules/<api>/openapi.json` | OpenAPI 3.0 document of one API |
| `/api/modules/<api>/v1/openapi.json` | the same, for one version of the API |

Query parameters of `openapi.json`:

* `lang=nl` returns the texts in Dutch. The default is English; the `Accept-Language` header is not used.
* `openapi=3.1` returns an OpenAPI 3.1 document.

These documents can be read without signing in. The endpoints themselves need authentication.

If you are signed in to `/vwm/` in the same browser, **Try it out** in Swagger runs requests with your own session:
as yourself, with your own rights, on the live data of the site.

## 2. Scopes

A scope is the right to use a part of an API, such as `mailings:read` or `pages:write`. Swagger shows which scopes an
operation needs.

* Scopes are granted to **groups** and to **individual users**, on the tab **Authorized scopes** ("Geautoriseerde
  scopes") of the group or user. A user has the scopes of all their groups and their own scopes together. Scopes for
  individual users need the package versions listed in the [developer's guide](developers-guide/api.md#packages).
* Members of the administrators group (id 1) have every scope.
* If you are not an administrator, you can only change the scopes on a group or user that you have yourself. Other
  scopes that the group or user already has are kept. You cannot change the scopes of your own account.
* An access key or OAuth token can only **limit** the scopes of its user, never extend them. This is checked on every
  request: when a user loses a scope, because it is removed from the user or from a group, the existing keys of that
  user lose it too.
* An API can check more than scopes. The CMS API also applies the read and write rights of the content itself.

After installing the CMS API on an existing site, the CMS scopes of the groups can be derived from their existing
back-end rights. Check the result with `--dry-run` first:

```bash
php script/run.php CmsApi:SeedGroupScopes --dry-run
```

```bash
php script/run.php CmsApi:SeedGroupScopes
```

## 3. Authentication

| Method | Use it for | Scopes |
|---|---|---|
| back-end session (cookie) | trying out endpoints in Swagger | all scopes that you have |
| access key | scripts and integrations of your own | the scopes selected for the key |
| OAuth 2.0 | applications that act on behalf of users | the scopes the user agreed to |

A request that sends an `Authorization: Bearer` header is only judged by that token; the session is then ignored.

### Access keys

Create a key for yourself under **My Account** ("Mijn gegevens") > **Access keys**. Users with access to user
management can manage the keys of another user on the **Access keys** tab of that user. Unless they are an
administrator, they need to share a group with that user.

* Select only the scopes that the integration needs. You can select scopes that the owner of the key has; for a key
  of another user, you also need to have them yourself.
* A new key is valid for 30 days by default. You can choose another end date when creating it. A key without an end
  date does not expire; avoid that.
* A key cannot be changed afterwards, so it cannot be extended either. Create a new key and revoke the old one.
* The complete key is shown **once**, directly after creating it. Only a hash of the secret part is stored.
* A revoked key stops working immediately. A key can only be deleted after it was revoked or has expired.

Send the key as a bearer token:

```bash
curl -H "Authorization: Bearer <access key>" https://<domain>/api/modules/vwm/v1/me
```

For an integration that should not act as a person, create a **system user**:

1. Choose **Add System User** ("Systeemgebruiker toevoegen") in user management. Enter only the first part of the
   username: a fixed domain is added to it, by which e-Grip recognizes system users. Normal users cannot get a username
   with that domain.
2. Save the user, open it again and select the scopes the integration needs on the tab **Authorized scopes**.
3. Create a key on the tab **Access keys**.

A group is only needed for rights other than scopes, such as the read and write rights that the CMS API checks.
Users that were created for an integration before system users had this domain are treated as normal users.

### OAuth 2.0

Create a client under **OAuth clients** in the user management panel:

* **Redirect URIs**: one per line. The URI in a request must match one of them exactly.
* **Confidential**: "Yes" for a server application that can keep a secret, "No" for an application that cannot, such
  as a browser or desktop application. A public client must use PKCE.
* **Allowed scopes**: the scopes the client may request. Select at least one: scopes that are not selected are
  dropped from a request, and a request without any allowed scope is refused.

The client id and secret are generated. The secret is shown **once**.

| | |
|---|---|
| Authorization URL | `https://<domain>/oauth/authorize` |
| Token URL | `https://<domain>/oauth/token` |
| Discovery | `https://<domain>/.well-known/oauth-authorization-server` |
| Grant types | `authorization_code`, `refresh_token` |
| PKCE | `S256`; required for public clients, recommended for all |

The user signs in to the back end and gets a consent screen with the requested scopes that both the client and the
user have. The user can clear scopes before allowing access.

* An authorization code is valid for 5 minutes, an access token for 1 hour and a refresh token for 30 days.
* Every refresh returns a new refresh token, and the previous access and refresh tokens stop working.
* A user has one authorization per client. Authorizing the same client again replaces the previous one.
* Clients have to be created by hand: dynamic client registration is not supported.

To use OAuth from Swagger, add `https://<domain>/api/modules/oauth2-redirect.html` to the redirect URIs of the client.

## 4. Requests and responses

Requests and responses use JSON. XML is not supported. Files, such as visuals in the CMS API, are uploaded as
`multipart/form-data` with a `file` part.

### Lists

A list returns `{"paging": {...}, "items": [...]}`. `paging` has `limit`, `offset` and `total`, and depending on the
API also `hasMore` and `nextOffset`. Most lists accept these parameters; Swagger shows what each operation supports.

| Parameter | Meaning |
|---|---|
| `limit`, `offset` | page size (default 20, at most 200) and start |
| `orderBy` | comma separated fields, `-` in front for descending: `orderBy=-datetimeCreated,title` |
| `ids` | only these items: `ids=1,2,3` |
| `fields` | only return these fields: `fields=title,status` |
| `expand` | also return these optional fields |

### Writing

* `POST` creates an item and answers `201` with a `Location` header, `PATCH` changes only the fields that are sent,
  `PUT` replaces the item, and `DELETE` answers `204`.
* `dryRun=true` validates a write and returns the result without storing anything, on the operations that document it.
* To avoid overwriting a change made by someone else, send the `ETag` of a read back as `If-Match` with the update,
  where this is documented. If the item has changed in the meantime, the answer is `412`.

### Errors

A `400` or a validation conflict (`409`) contains a list of errors, one per problem. `field` and `allowed` are only
present when they apply:

```json
{"errors": [{"code": "required_field", "message": "The field \"title\" is required.", "field": "title"}]}
```

Other errors are a single object with `code` and `message`. Let software react to `code`; messages are in English and
can change.

| Status | Meaning |
|---|---|
| `400` | invalid request, for example `required_field`, `unknown_field`, `invalid_type`, `invalid_enum` or `invalid_json` |
| `401` | `unauthorized`: no credentials, or an invalid, expired or revoked key or token |
| `403` | `forbidden`: a scope or right is missing |
| `404` | `not_found`: unknown API, endpoint or item |
| `405` | `method_not_allowed` |
| `409` | the item cannot be deleted or changed, for example because it is still in use |
| `412` | `precondition_failed`: the item changed since it was read |
| `429` | `rate_limited`: wait for the number of seconds in `Retry-After`; only on sites with a rate limiter |
| `500` | `server_error`: the details are in the log of the site |

## 5. Handling keys and secrets

* Limit every key and client to the scopes it needs, and keep the default validity of 30 days where possible.
* Store keys, tokens and client secrets in a secure place. Never put them in source code, URLs or documents.
* Revoke a key as soon as it is no longer needed or may have leaked.
* A lost secret cannot be shown again: create a new key or client and revoke or delete the old one.
