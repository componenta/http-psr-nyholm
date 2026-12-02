# Componenta HTTP PSR Nyholm

Nyholm PSR-7 and PSR-17 integration for Componenta HTTP. The package registers `Nyholm\Psr7\Factory\Psr17Factory` and aliases all standard PSR-17 factory interfaces to it.

## Installation

```bash
composer require componenta/http-psr "componenta/http-psr-nyholm:^2.0"
```

Version 2 supports PHP 8.4 and later within PHP 8.x, as well as Componenta Config 3 and 4. It requires `nyholm/psr7:^1.8.3`. If your project pins an earlier Nyholm version, raise that constraint before upgrading the adapter.

## Registered Services

`Componenta\Http\Psr7\Nyholm\ConfigProvider` registers `Psr17Factory` and aliases:

- `RequestFactoryInterface`
- `ResponseFactoryInterface`
- `ServerRequestFactoryInterface`
- `StreamFactoryInterface`
- `UploadedFileFactoryInterface`
- `UriFactoryInterface`

## Boundary

All six aliases resolve to one Nyholm factory. The messages and streams follow Nyholm's native behavior. A stream created from a resource shares its cursor and can return the still-open resource via `detach()`.

`componenta/http-psr` configures server request creation. `componenta/http-emitter` emits the response.
