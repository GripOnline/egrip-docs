# REST API

[← Developer's guide](../developers-guide.md)

e-Grip 4 has a REST API framework in `grip/vwm` (namespace `Grip\Vwm\Api`). A plugin describes an API in one XML file.
The framework handles routing, authentication, validation, reading and writing entities, and the OpenAPI
documentation. This chapter describes how to add an API. How to call one is described in
[Using the e-Grip API](../using-the-api.md).

> **Verified** against `grip/vwm` 1.57.1, `grip/vwm-legacy-site` 1.66.1, `egrip-plugin-vwm-api` 1.0.0,
> `egrip-plugin-cms-api` 1.0.0 and `egrip-plugin-ml-api` 1.2.1.

## Packages

| Package | Role |
|---|---|
| `grip/vwm` | the framework: `ApiRegistry`, `ApiController`, base actions, OpenAPI, OAuth service |
| `grip/egrip-plugin-vwm-api` | the route `/api/modules/*`, the `modules` mount, the `vwm` API and the OAuth discovery document |
| `grip/egrip-plugin-cms-api`, `grip/egrip-plugin-ml-api` | the `cms` and `ml` APIs; their classes are in `grip/cms` and `grip/ml` |
| `grip/vwm-legacy-site`, `grip/egrip-plugin-vwm-legacy-site` | the consent screen and token action, and the routes `/oauth/authorize` and `/oauth/token` |
| `grip/egrip-plugin-auth-module`, `grip/egrip-plugin-vwm-module` | back-end screens for scopes of groups and users, system users, access keys and OAuth clients |
| `grip/egrip-plugin-vwm-schema` (4.4.0 or later) | the tables `vwm_group_allowedscope`, `vwm_user_accesskey`, `vwm_oauth_client` and `vwm_oauth_authorization`; from 4.7.0 also `vwm_user_allowedscope` |

Scopes for individual users and system users with a fixed domain need `grip/vwm` 1.58.0, `grip/pear-vwm` 1.90.0,
`grip/vwm-legacy-site` 1.69.0, `egrip-plugin-auth-module` 1.6.0 and `egrip-plugin-vwm-schema` 4.7.0, or later versions.
Update these packages together and execute the schema updates afterwards: with an older `grip/pear-vwm`, the scopes of
a user are not saved and no error is shown.

## How a request is handled

1. The route sends the request to `ApiController`, which finds the **mount** that the URL belongs to, the API, and the
   endpoint and method in the configuration of that API.
2. The credentials are resolved: access key, OAuth token, or the back-end session. The scopes of the method are
   compared with the scopes of the user and the user's groups, limited to those of the key or token.
3. The query and path parameters are validated.
4. The **action** runs. A base action uses a **validator**, a **persister** and a **translator** for this.
5. The result is returned as JSON, limited to the fields in the schema. Exceptions become a standard error response;
   an unexpected exception is logged and answered with a generic `500`.

## Adding an API

### 1. Register it in a plugin

The API directory contains `config/api.xml` and `lang/texts.<lang>.xml`.

```php
use Grip\Vwm\Plugin\AbstractPlugin;

class Plugin extends AbstractPlugin
{
    public function getEventHooks()
    {
        return array(
            'ApiRegistry.initialize' => array($this, 'onApiRegistryInitialize'),
            'ApiMount.initialize' => array($this, 'onApiMountInitialize'),
        );
    }

    public function onApiRegistryInitialize($apiRegistry)
    {
        $apiRegistry->registerApi('<api>', dirname(__DIR__) . DIRECTORY_SEPARATOR);
    }

    public function onApiMountInitialize($apiRegistry, $apiMount)
    {
        if ($apiMount->getName() === 'modules') {
            $apiMount->registerApi('<api>');
        }
    }
}
```

Registering an API does not publish it. That only happens when it is added to a mount, as in the second listener. The
API is then available at `/api/modules/<api>/`.

### 2. Describe it in config/api.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<api xmlns="http://www.e-grip.nl/vwm/api-config" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://www.e-grip.nl/vwm/api-config https://repo.hosting.grip.nl/schema/vwm/api.xsd">

  <scopes>
    <scope name="orders:read">
      <description name="ReadOrders" />
    </scope>
    <scope name="orders:write">
      <description name="WriteOrders" />
    </scope>
  </scopes>

  <endpoints>
    <endpoint path="v1/orders">
      <title name="Orders" />
      <methods>
        <method name="GET" operation-id="listOrders" class="ListAction"
          entity-class="Grip\Site\Model\Order" model-class="Grip\Site\Api\Model\Order">
          <title name="ListOrders" />
          <scope-ref name="orders:read" />
          <parameters>
            <parameter in="query" name="status" type="string" enum="open,closed" />
          </parameters>
        </method>
        <method name="POST" operation-id="createOrder" class="CreateAction"
          entity-class="Grip\Site\Model\Order" model-class="Grip\Site\Api\Model\Order">
          <title name="CreateOrder" />
          <scope-ref name="orders:write" />
        </method>
      </methods>
    </endpoint>
    <endpoint path="v1/orders/{orderId}">
      <title name="Order" />
      <parameters>
        <parameter in="path" name="orderId" type="integer" />
      </parameters>
      <methods>
        <method name="GET" operation-id="getOrder" class="ReadAction"
          entity-class="Grip\Site\Model\Order" model-class="Grip\Site\Api\Model\Order">
          <title name="GetOrder" />
          <scope-ref name="orders:read" />
        </method>
      </methods>
    </endpoint>
  </endpoints>

  <schemas>
    <schema name="Order" class="Grip\Site\Api\Model\Order">
      <field name="id" type="integer" readonly="true" />
      <field name="reference" type="string" max-length="20">
        <description name="OrderReference" />
        <rule type="required" />
      </field>
      <field name="status" type="string" enum="open,closed" default="open" />
    </schema>
  </schemas>
</api>
```

* **Put a `scope-ref` on every method.** A method without one can be called by every authenticated user. A
  `scope-ref` belongs to a method; it cannot be set on an endpoint.
* The `name` of a title or description is a language key, not a text: `<title name="Orders" />` is the text
  `TitleOrders`, and `<description name="ReadOrders" />` is `DescriptionReadOrders`. The texts are in
  `lang/texts.en.xml` and `lang/texts.nl.xml`.
* The `entity-class` is the class that the `EntityManager` stores (see [Entities](entities.md)). The `model-class` is
  the API model: what callers see. Only fields in the schema are returned or can be written.
* There are no defaults per module: a custom validator, persister or translator is set on each method that needs it.

Replace `Grip\Site` with the namespace of your own classes. The
[XML schema](https://repo.hosting.grip.nl/schema/vwm/api.xsd) defines every element and attribute, including nested
schemas with joins, discriminators, links and lookups. The options for fields, parameters and methods are explained
in `docs/api-config-mcp.md` in the `php-vwm` repository; the installed Composer package does not contain that file.

## Actions

A class name without a namespace is a base action from `Grip\Vwm\Api\Action`:

| Action | Purpose |
|---|---|
| `ListAction` | filtering, sorting and paging; declared query parameters are the filters |
| `ReadAction` | one item |
| `CreateAction` | create an item |
| `UpdateAction` | `PUT` (replace) and `PATCH` (change the fields that are sent) |
| `DeleteAction` | delete an item, unless the validator refuses it (`409`) |

Attributes of a `<method>` replace a part of a base action:

| Attribute | Interface | Purpose |
|---|---|---|
| `validator` | `Validation\RequestValidator`, or `Validation\DeleteValidator` for a delete | extra validation rules |
| `persister` | `Persistence\Persister` | how the values are written to the entity |
| `translator` | `Translator\Translator` | how an entity becomes an API model |

For other behaviour, set `class` to your own class that extends `Grip\Vwm\Api\Action\Action` or one of the base
actions. Implement the interfaces in `Grip\Vwm\Api\Interceptor` to receive the context, request or configuration.
Throw a `NotFoundException`, `BadRequestException` or `ValidationException` (`Grip\Vwm\Api\Exception`) for an error
response.

An action requires authentication, unless it implements `Interceptor\SecurityAware` and returns `false` from
`needsSecurity()`.

## Logging writes

The base actions **do not log** writes. `Grip\Vwm\Api\Log\DefaultWriteLogger` writes a row to `vwm_activitylog` (the
"Log" tabs in the back end) and an entry to the framework log. Call it from a persister or action, after the change
was stored:

```php
$log = $context->getLogRegistry() ? $context->getLogRegistry()->getLog('<Module>.Api') : null;
$writeLogger = new DefaultWriteLogger('<MODULE>', $context->getEntityManager(), $log);
$writeLogger->logWrite($request, new WriteLogEntry('EditOrder', $order->getId(), 'Order', $order->getReference(), array('status')));
```

The CMS API logs all its writes this way. The ML API does not log its writes yet.

## Mounts

A mount is a URL with a list of APIs. `egrip-plugin-vwm-api` creates the mount `modules` at `/api/modules`. A site can
add its own, for example to publish a few APIs to a partner under a separate URL. Create the mount in a listener of
`ApiRegistry.initialized`, add APIs to it in `ApiMount.initialize`, and register a route:

```php
// ApiRegistry.initialized
$apiRegistry->registerMount('partner', '/api/partner');

// RouteRegistry.initialize
$routeRegistry->registerRoute('partnerApi', '/api/partner/*', \Grip\Vwm\Api\Controller\ApiController::class);
```

`registerSingleApiMount($name, $basePath, $apiName)` publishes one API without its name in the URL. A separate URL is
not a form of security: authentication and scopes work the same on every mount, and the documentation is public. See
`docs/api-mounts.md` in the `php-vwm` repository.

## Optional features

These are off until a plugin or site turns them on:

| Feature | How |
|---|---|
| Rate limiting (`429`) | `$apiRegistry->setRateLimiter(new DefaultRateLimiter($store, $limits))` in `ApiRegistry.initialize`, with a `RateLimitStore` that keeps its counters between requests |
| `Idempotency-Key` on `POST` | `$apiRegistry->setIdempotencyStore($store)` with your own `IdempotencyStore` |
| OAuth protected resource metadata (RFC 9728) | route `/.well-known/oauth-protected-resource` and `/.well-known/oauth-protected-resource/*` to `Grip\Vwm\Auth\Controller\OAuthProtectedResourceController`; no standard plugin does this yet |

The memory stores in `grip/vwm` are for tests only: they do not keep anything between requests.

## Not available yet

* An MCP server. The OpenAPI document does contain hints for generating MCP tools (`x-mcp`, `x-lookup`, links).
* API endpoints for managing users, groups and rights.
* XML requests and responses. `SerializerRegistry` can hold several formats, but only JSON is registered.
* Dynamic client registration for OAuth.
