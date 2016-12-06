```php

class Layout extends View
{
     protected function doDisplay()
     {?>
         <html>
            <body>
                <? $this->content() ?>
            </body>
         </html>
     <?}

    protected function content()
    {?>
        Content
    <?}
}


class MainPage extends Layout
{
    protected function content()
    {?>
        Hello, <?= $this->foo ?>!
    <?}
}



```

```php
$view = new MainPage();
echo $view->render(['foo' => 'World']);
```