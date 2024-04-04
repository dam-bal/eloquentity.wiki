# Relationships

```php
public function books(): HasMany
{
    return $this->hasMany(Book::class);
}
```