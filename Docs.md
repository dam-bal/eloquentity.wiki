# Relationships

Eloquentity can map relationships

```php
public function books(): HasMany
{
    return $this->hasMany(Book::class);
}
```

```php
class Entity
{
    /** @param Book[] */
    private array $books = [];
}
```