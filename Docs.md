# Relationships

Eloquentity can map relationships

```php
public function books(): HasMany
{
    return $this->hasMany(Book::class);
}
```

```php
class Book
{
    // ...
}

class Entity
{
    /** @param Book[] */
    private array $books = [];
}
```