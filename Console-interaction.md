## Run command

```php
$result = $this->runCommand('command:name', ['argument1'], ['First input']);
```

## Command result assertions

```php
$result->assertOk();
$result->assertSee('Search this text in command output');
```