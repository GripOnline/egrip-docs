# Restricting back-end access by IP address

Access to the back-end (`/vwm/`) can be limited to a list of allowed IP addresses and ranges. This guide describes how
to manage that list, how entries expire, and what to do when nobody has access anymore.

An end date, a timeout and the last use of an entry need these packages:

| Package | Version | Contents |
|---|---|---|
| `grip/egrip-plugin-vwm-schema` | 4.6.0 or later | the new database columns; run the database updates after installing it |
| `grip/pear-vwm` | 1.89.0 or later | the access check, including expiry |
| `grip/vwm-legacy-site` | later than 1.66.1 | registering logins, checks in the form, status in the list |
| `grip/egrip-plugin-auth-module` | later than 1.4.1 | the fields and columns in the back-end |

Update them together. With older versions the list only has an address and remarks, and entries never expire.

## 1. How the check works

* **An empty list means no restriction**: the back-end can be reached from every IP address.
* As soon as the list has at least one entry, only addresses that match a valid entry have access. Others get a
  `403 Forbidden` page that shows their IP address, before they can sign in.
* The check is done on every request for a protected back-end page, not only when signing in. Someone who is already
  signed in loses access when the entry for their address expires or is removed.
* The restriction applies to all users, including administrators.
* **Expired entries still count as entries.** If all entries have expired, nobody has access; the back-end does not
  become open to everyone.

The list does **not** restrict the REST API (`/api/modules/...`). Access to the API is controlled by scopes, access keys
and OAuth 2.0, see [using-the-api.md](using-the-api.md).

The address that is checked is `REMOTE_ADDR`, as PHP receives it. Behind a proxy or load balancer, the web server must be
configured to pass on the address of the visitor. Otherwise every visitor seems to come from the proxy, and allowing that
address allows everyone. The `X-Forwarded-For` header is not read by the check itself.

## 2. Managing the list

Open **User Management > Access** ("Gebruikersbeheer > Toegangbeheer"). Adding, changing and deleting entries requires
the right for the action `EditAllowedIP`.

While the list is empty, the only button is **Allow current IP address** ("Huidig IP-adres toestaan"). It adds your own
address first, so that you do not lock yourself out. From then on, the restriction is active and you can add others.

| Field | Meaning |
|---|---|
| IP Address | an address or a range, see below |
| Remarks | free text, for instance whose address it is |
| Expires at (optional) | date and time from which the entry is no longer valid |
| Expires after number of days without login (optional) | timeout in whole days, 3650 at most |
| Last used at | last successful login from an address that matches the entry; read-only |

The list also shows the status of each entry: **Active** or **Expired**.

### Addresses and ranges

IPv4 and IPv6 are supported, as a single address or as a range in CIDR notation:

| Example | Allows |
|---|---|
| `192.0.2.10` | one IPv4 address |
| `192.0.2.0/24` | `192.0.2.0` up to and including `192.0.2.255` |
| `2001:db8::1` | one IPv6 address |
| `2001:db8::/32` | all IPv6 addresses that start with `2001:db8:` |

An IPv4 entry never matches an IPv6 address, or the other way around. If users can reach the site over both, add both.
An entry with an invalid address or range, for instance one that was saved by an older version, never gives access.

### Protection against locking yourself out

* The form refuses a change that would remove access for your current IP address.
* The list does not let you delete the only valid entry that matches your current address, unless it is the only entry in the list.
  Deleting that one removes the restriction altogether.
* The list shows a warning when all entries can expire.

## 3. Expiry

An entry without an end date and without a timeout never expires. If both are set, the entry expires as soon as one of
them has been reached.

* **End date**: the entry is valid until that moment.
* **Timeout**: the number of days is counted from the last login or the last change of the entry, whichever is the most
  recent. Saving an entry therefore restarts its timeout.

Only a completed login counts as use, including the verification code if the user needs one. Working in a session that
is already open does not count. A login is registered for every valid entry that matches the address, so a range is kept
valid by a login from any address in it.

Expired entries stay in the list. To make one valid again, change or clear its end date, or save it again to restart the
timeout. This has to be done by someone who still has access.

**Keep at least one entry without an end date and without a timeout**, for an address that will remain available, such as
the fixed address of an office or VPN.

## 4. When nobody has access anymore

If all entries have expired, or the remaining addresses are no longer in use, the list can only be repaired in the
database. Look at the entries first:

```sql
SELECT id, ip_address, remarks, last_used_at, expires_at, idle_timeout_days, datetime_modified
FROM vwm_resource_accesslist
WHERE resource = 'vwm';
```

If one of them still has the right address, remove its end date and timeout:

```sql
UPDATE vwm_resource_accesslist
SET expires_at = NULL, idle_timeout_days = NULL
WHERE id = <id>;
```

Otherwise, set the right address as well:

```sql
UPDATE vwm_resource_accesslist
SET ip_address = '<ip address>', expires_at = NULL, idle_timeout_days = NULL
WHERE id = <id>;
```

The `403` page shows the address to use. Do not delete all entries to regain access: that opens the back-end to every IP
address.
