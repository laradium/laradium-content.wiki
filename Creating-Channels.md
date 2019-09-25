Laradium content provides a custom command to help you quickly create new channels:
```
php artisan laradium:channel Blog
```
To simultaneously create a translation model for the channel, add the --t flag:

This will create a new Channel under `App\Laradium\Channels`.
```php
<?php

namespace App\Laradium\Channels;

use App\Models\Channels\Blog;
use Laradium\Laradium\Base\FieldSet;
use Laradium\Laradium\Content\Models\Page;

Class BlogChannel
{

    /**
     * @param FieldSet $set
     */
    public function fields(FieldSet $set)
    {
        $set->morphTo(Blog::class, Page::class)->fields(function (FieldSet $set) {
            $set->text('author');
            $set->wysiwyg('content');
        })->morphName('content');

        $set->widgetConstructor();
    }
}
```
Create a model for the Blog channel where you can specify all your needed columns. Use `->morphTo()` method to add said columns to your channel.

***
[Creating Widgets ➜](https://github.com/laradium/laradium-content/wiki/Creating-Widgets)