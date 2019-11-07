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

## Assertions

* [assertOk](#assertOk)
* [assertNotFound](#assertNotFound)
* [assertForbidden](#assertForbidden)
* [assertUnauthorized](#assertUnauthorized)
* [assertRedirect](#assertRedirect)
* [assertSee](#assertSee)
* [assertSeeAll](#assertSeeAll)
* [assertDontSee](#assertDontSee)
* [assertDontSeeAny](#assertDontSeeAny)
* [assertExactJson](#assertExactJson)
* [assertViewIs](#assertViewIs)

### assertOk
Assert that the response has a 200 status code

```php
$response->assertOk();
```

### assertNotFound
Assert that the response has a not found status code

```php
$response->assertNotFound();
```

### assertForbidden
Assert that the response has a forbidden status code

```php
$response->assertForbidden();
```

### assertUnauthorized
Assert that the response has a forbidden status code

```php
$response->assertUnauthorized();
```

### assertRedirect
Assert that the response is a redirect. If a redirect url is provided assert that the redirect location match that url.

```php
$response->assertRedirect();

$response->assertRedirect('/your-url');
```

### assertSee
Assert that the given string is contained within the response

```php
$response->assertSee('Assert that response content has this text');
```

### assertSeeAll
Assert that the given strings are contained within the response

```php
$response->assertSeeAll(['First needle', 'Second needle']);
```

### assertDontSee
Assert that the given string is not contained within the response

```php
$response->assertDontSee('Assert that response content does not have this text');
```

### assertDontSeeAny
Assert that the given strings are not contained within the response

```php
$response->assertDontSeeAny(['First needle', 'Second needle']);
```

### assertExactJson
Assert that the response contains an exact match of the given JSON data

```php
$response->assertExactJson(['id' => 30, 'name' => 'dummy']);
```

### assertViewIs
Assert that the given view was returned by the route

```php
$response->assertViewIs('expected_view.html.twig);
```