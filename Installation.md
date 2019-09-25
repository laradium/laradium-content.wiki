## For local use
1. Add this to your project repositories list in `composer.json` file:
```json
"repositories": [
    {
      "type": "path",
      "url": "../packages/laradium"
    },
    {
      "type": "path",
      "url": "../packages/laradium-content"
    }
  ]
```

Directory structure should look like this:
```
-Project
-packages
--laradium
--laradium-content
```

## For global use
1. Add this to your project repositories list in `composer.json` file:
```json
"repositories": [
        {
            "type": "git",
            "url": "https://github.com/laradium/laradium.git"
        },
        {
            "type": "git",
            "url": "https://github.com/laradium/laradium-content.git"
        }
    ]
```

2. `composer require laradium/laradium-content dev-master`.
3. `php artisan vendor:publish --tag=laradium-content`.
4. Configure `config/laradium.php` file with your preferences.
5. Add `widgetConstructor` field to your `config/laradium.php` field list.
```php
'widgetConstructor' => \Laradium\Laradium\Content\Base\Fields\WidgetConstructor::class
```
***
[Creating Channels ➜](https://github.com/laradium/laradium-content/wiki/Creating-Channels)

