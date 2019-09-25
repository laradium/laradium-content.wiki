Laradium content provides a custom command to help you quickly create new widgets:
```
php artisan laradium:widget AboutUs
```
To simultaneously create a translation model for the widget, add the --t flag:
```
php artisan laradium:widget AboutUs --t
```

This will create a widget under `App\Laradium\Widgets`.
```php
<?php

namespace App\Laradium\Widgets;

use App\Models\Widgets\AboutUs;
use Laradium\Laradium\Base\FieldSet;
use Laradium\Laradium\Content\Base\AbstractWidget;

class AboutUs extends AbstractWidget
{

    /**
     * @var string
     */
    protected $model = AboutUs::class;

    /**
     * @var string
     */
    protected $view = 'widgets.AboutUs';

    /**
     * @param FieldSet $set
     * @return mixed|void
     */
    public function fields(FieldSet $set)
    {
        $set->text('title')->translatable();
        $set->text('description')->translatable();
        $set->hasMany('team_members')->fields(function (FieldSet $set) {
            $set->text('name')->translatable();
            $set->email('email')->translatable();
        })->sortable('sequence_no');
    }
}
```

You can specify your fields under the `fields` method. For all available field methods see [Laradium Wiki Fields section](https://github.com/laradium/laradium/wiki/Basic-Fields).

To use translations in your widget see [Laradium Wiki Translations section](https://github.com/laradium/laradium/wiki/Usage-%7C-Translations).

***
[Views ➜](https://github.com/laradium/laradium-content/wiki/Views)
