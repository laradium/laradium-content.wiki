In your widget class add the corresponding view name:
```php
protected $view = 'widgets.about';
```

Data from the widget model will be available as a collection under the `$widget` variable in your view. 

```blade
<div class="container">
    <div class="text-cover">
        <img src="{{ $widget->image->url() }}" alt="logo" class="logo">
        <h4 class="title">{{ $widget->headline }}</h4>

        <p class="text">
            {{ $widget->text }}
        </p>
    </div>
</div>
```


***
[Page Resolver ➜](https://github.com/laradium/laradium-content/wiki/Page-Resolver)