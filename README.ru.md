# Componenta HTTP PSR Nyholm

Интеграция Nyholm PSR-7 и PSR-17 для Componenta HTTP. Пакет регистрирует `Nyholm\Psr7\Factory\Psr17Factory` и назначает на него все стандартные интерфейсы PSR-17 фабрик.

## Установка

```bash
composer require componenta/http-psr "componenta/http-psr-nyholm:^2.0.1"
```

Версия 2 поддерживает PHP 8.4 и новее в пределах PHP 8.x, а также Componenta Config ^4.1. Требуется `nyholm/psr7:^1.8.3`. Если в проекте закреплена более ранняя версия Nyholm, обновите это ограничение перед переходом на адаптер 2.x.

## Что регистрирует пакет

`Componenta\Http\Psr7\Nyholm\ConfigProvider` регистрирует `Psr17Factory` и псевдонимы:

- `RequestFactoryInterface`
- `ResponseFactoryInterface`
- `ServerRequestFactoryInterface`
- `StreamFactoryInterface`
- `UploadedFileFactoryInterface`
- `UriFactoryInterface`

## Граница пакета

Все шесть псевдонимов разрешаются в одну фабрику Nyholm. Сообщения и потоки сохраняют поведение Nyholm. Поток, созданный из ресурса, разделяет с ним положение курсора и может вернуть открытый ресурс через `detach()`.

Создание серверного запроса настраивает `componenta/http-psr`. Отправку ответа выполняет `componenta/http-emitter`.
