## Making HTTP Requests

### Request with GET method

```php
$response = $this->get('/uri');
```

### Request with POST method

```php
$response = $this->post('/uri');
```

### Request with logged user

```php
$this->loadFixtures([LoadUserData::class]);

$user = $this->getReference(LoadUserData::USER);

$response = $this->loginAs($user)->get('/uri');

```

### Getting the Crawler
```php
$crawler = $response->getCrawler();
```

### Response assertions

```php
$response->assertOk();
$response->assertNotFound();
$response->assertForbidden();
$response->assertUnauthorized();
$response->assertSee('Assert that response content has this text');
$response->assertDontSee('Assert that response content does not have this text');
$response->assertExactJson(['id' => 30, 'name' => 'dummy']);
```