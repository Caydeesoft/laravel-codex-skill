# Eloquent Standards

Version: 1.0

---

# Purpose

This document defines the standards for using Laravel Eloquent within this
project.

The goals are:

- Readable code
- Predictable behavior
- High performance
- Maintainability
- Security
- Consistency

Always prefer Laravel's native Eloquent features before writing custom SQL.

---

# General Principles

Eloquent models represent business entities.

A model should:

- Define relationships
- Define casts
- Define scopes
- Define accessors
- Define mutators
- Define computed attributes
- Define reusable query methods

Avoid placing unrelated business logic inside models.

Complex business workflows belong in Service classes.

---

# Primary Keys

Always use ULIDs.

Example:

```php
use Illuminate\Database\Eloquent\Concerns\HasUlids;

class User extends Model
{
    use HasUlids;
}
```

Never use auto-increment IDs unless legacy compatibility requires it.

---

# Mass Assignment

Always use:

```php
protected $fillable = [];
```

or

```php
protected $guarded = [];
```

Never leave mass assignment undefined.

Never use:

```php
$guarded = [];
```

unless every attribute is intentionally assignable.

---

# Table Names

Use Laravel conventions whenever possible.

Good:

users

orders

products

Bad:

tbl_users

user_master

customer_information_table

---

# Relationships

Always define relationships.

Prefer relationships over manual joins.

Good:

```php
public function company()
{
    return $this->belongsTo(Company::class);
}
```

Never repeatedly query related models manually.

---

# Relationship Naming

Relationship methods should be nouns.

Examples:

user()

company()

orders()

roles()

permissions()

Avoid:

getOrders()

fetchRoles()

loadCompany()

---

# Relationship Types

Use the correct relationship.

belongsTo()

hasOne()

hasMany()

belongsToMany()

morphOne()

morphMany()

morphTo()

morphToMany()

---

# Eager Loading

Always eager load relationships that will be used.

Good:

```php
User::with('roles')->get();
```

Avoid:

```php
foreach ($users as $user) {
    $user->roles;
}
```

This creates N+1 queries.

---

# Lazy Loading

Disable lazy loading in development.

```php
Model::preventLazyLoading();
```

Detect N+1 problems early.

---

# Select Columns

Never retrieve unnecessary columns.

Good:

```php
User::select('id','name')->get();
```

Avoid:

```php
User::all();
```

when only two columns are needed.

---

# Query Builder

Prefer expressive Eloquent.

Good:

```php
User::whereActive()
    ->latest()
    ->paginate();
```

Avoid deeply nested query chains that reduce readability.

---

# Local Scopes

Reusable filters belong in scopes.

Example:

```php
public function scopeActive($query)
{
    return $query->where('active', true);
}
```

Use:

```php
User::active()->get();
```

---

# Global Scopes

Use only when every query should include the constraint.

Examples:

Tenant isolation

Soft deletes

Active records

Avoid unnecessary global scopes.

---

# Attribute Casting

Always cast values.

Example:

```php
protected function casts(): array
{
    return [
        'email_verified_at' => 'datetime',
        'active' => 'boolean',
        'metadata' => 'array',
        'price' => 'decimal:2',
    ];
}
```

Avoid manual casting throughout the application.

---

# Accessors

Use accessors for presentation.

Example:

```php
protected function fullName(): Attribute
{
    return Attribute::make(
        get: fn () => "{$this->first_name} {$this->last_name}"
    );
}
```

Do not use accessors for expensive database operations.

---

# Mutators

Normalize data before saving.

Examples:

Trim strings

Uppercase codes

Lowercase emails

Hash values where appropriate

---

# Appended Attributes

Only append lightweight computed values.

Avoid expensive accessors in:

```php
protected $appends = [];
```

---

# Soft Deletes

Use SoftDeletes where records should remain recoverable.

Avoid permanently deleting business data unless required.

---

# Route Model Binding

Prefer implicit model binding.

Good:

```php
public function show(User $user)
```

Avoid:

```php
User::find($id);
```

inside controllers.

---

# Query Performance

Avoid:

N+1 queries

Repeated COUNT queries

Repeated EXISTS queries

Repeated aggregate queries

Prefer:

withCount()

withExists()

withSum()

withAvg()

withMax()

withMin()

---

# Chunking

Large datasets should use:

```php
chunk()

chunkById()

lazy()

cursor()
```

Never load millions of records into memory.

---

# Pagination

Use pagination for listings.

Prefer:

```php
paginate()

simplePaginate()

cursorPaginate()
```

Avoid returning entire datasets.

---

# Transactions

Wrap related writes inside transactions.

Example:

```php
DB::transaction(function () {
    ...
});
```

Especially:

Payments

Inventory

Accounting

Messaging credits

---

# Raw Queries

Prefer Eloquent.

Use raw SQL only when:

Performance requires it

Database-specific features are needed

Window functions

CTEs

Document why raw SQL was necessary.

---

# Repository Pattern

Do not introduce repositories for every model.

Use repositories only when:

Multiple data sources exist

Complex querying is reused

External APIs are mixed with database queries

Otherwise Eloquent is sufficient.

---

# Model Events

Use model events sparingly.

Good:

created

updated

deleted

Avoid heavy logic.

Complex work should dispatch jobs.

---

# Observers

Observers are preferred over cluttering models.

Examples:

Audit logs

Notifications

Statistics

Activity tracking

---

# Model Constants

Use constants or enums instead of magic strings.

Good:

```php
const STATUS_ACTIVE = 'active';
```

Better:

PHP Enums.

---

# Hidden Attributes

Always hide sensitive fields.

Example:

```php
protected $hidden = [
    'password',
    'remember_token',
];
```

---

# Visible Attributes

Use API Resources instead of relying on:

```php
$visible
```

for API responses.

---

# API Resources

Never return raw Eloquent models directly.

Always use:

JsonResource

ResourceCollection

---

# Multi-Tenancy

Every tenant-aware query must respect tenant boundaries.

Never expose records across tenants.

Use:

Global scopes

Tenant middleware

Dedicated services

---

# Indexing

Frequently queried columns should be indexed.

Examples:

email

tenant_id

status

created_at

foreign keys

---

# Anti-Patterns

Avoid:

Model::all()

SELECT *

Database queries in Blade

Queries inside loops

Business logic inside models

Fat controllers

Repeated relationship loading

Ignoring eager loading

Returning raw models from APIs

---

# Review Checklist

Before completing work verify:

✓ Relationships defined

✓ Correct relationship type

✓ Fillable configured

✓ Casts configured

✓ Hidden fields protected

✓ Eager loading used

✓ No N+1 queries

✓ Scopes reused

✓ Pagination applied

✓ Transactions used where appropriate

✓ API Resources used

✓ No duplicated queries

✓ Indexes considered

✓ Multi-tenancy respected

✓ Performance reviewed

---

# Preferred Architecture

Controller

↓

Form Request

↓

Service

↓

Eloquent Models

↓

Database

Business rules should remain inside Services.

Models should focus on representing and querying data.

---

# Summary

Eloquent should remain expressive, predictable, and efficient.

Prefer Laravel conventions.

Avoid unnecessary abstractions.

Optimize for readability first, then performance, while ensuring correctness and maintainability.