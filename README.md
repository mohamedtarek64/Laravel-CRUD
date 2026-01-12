# CRUD Guide

This document covers only the Create, Read, Update, Delete (CRUD) functionality for the Laravel-CRUD project.

## Overview
This project provides a simple resource (e.g., `Post`, `User`, `Product`) with full CRUD support using:
- Routes (resource routes)
- Controller (resource controller methods)
- Model (Eloquent)
- Views (Blade templates) or API responses (JSON)

Replace `Resource` below with your actual model name (e.g., `Post`).

## Routes
Use resource routes in `routes/web.php` (or `routes/api.php` for APIs):

```php
Route::resource('resources', ResourceController::class);
```

This creates routes:
- GET /resources (index)
- GET /resources/create (create)
- POST /resources (store)
- GET /resources/{id} (show)
- GET /resources/{id}/edit (edit)
- PUT/PATCH /resources/{id} (update)
- DELETE /resources/{id} (destroy)

## Controller (ResourceController)
Typical resource controller methods:

- index(): return list of resources.
- create(): show form for creating.
- store(Request $r): validate & persist new resource.
- show($id): display a single resource.
- edit($id): show form for editing.
- update(Request $r, $id): validate & update.
- destroy($id): delete the resource.

Example skeleton:

```php
class ResourceController extends Controller
{
    public function index() {
        $items = Resource::paginate(10);
        return view('resources.index', compact('items'));
    }

    public function create() {
        return view('resources.create');
    }

    public function store(Request $request) {
        $data = $request->validate([/* rules */]);
        Resource::create($data);
        return redirect()->route('resources.index')->with('success', 'Created');
    }

    public function show(Resource $resource) {
        return view('resources.show', compact('resource'));
    }

    public function edit(Resource $resource) {
        return view('resources.edit', compact('resource'));
    }

    public function update(Request $request, Resource $resource) {
        $data = $request->validate([/* rules */]);
        $resource->update($data);
        return redirect()->route('resources.index')->with('success', 'Updated');
    }

    public function destroy(Resource $resource) {
        $resource->delete();
        return redirect()->route('resources.index')->with('success', 'Deleted');
    }
}
```

## Model
- Use `php artisan make:model Resource -m` to create model and migration.
- Add `$fillable` for mass assignment:

```php
class Resource extends Model
{
    protected $fillable = ['title','description', /* ... */];
}
```

## Migration
Example fields:

```php
Schema::create('resources', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('description')->nullable();
    $table->timestamps();
});
```

Run migrations:
```
php artisan migrate
```

## Views (Blade) — Basic patterns
- resources/index.blade.php — list with links to create/edit/show and delete form (method spoofing).
- resources/create.blade.php — form to POST to `resources.store`.
- resources/edit.blade.php — form to PUT/PATCH to `resources.update`.
- resources/show.blade.php — display single resource.

Include CSRF token and method spoofing for PUT/DELETE:
```blade
@csrf
@method('PUT') {{-- or DELETE --}}
```

## Validation
Use `$request->validate([...])` or Form Requests (`php artisan make:request ResourceRequest`) and type-hint in controller.

## API variant
Return JSON responses and use `routes/api.php` with `apiResource`:
```php
Route::apiResource('resources', ResourceApiController::class);
```

Example JSON responses:
```php
return response()->json(['data' => $resource], 200);
```

## Testing
Example feature tests:
- test index returns 200 and contains resources
- test store validates and creates record
- test update modifies record
- test destroy removes record

Use Laravel's testing helpers:
```php
$this->post(route('resources.store'), $data);
$this->assertDatabaseHas('resources', ['title' => $data['title']]);
```

## Common pitfalls / notes
- Ensure route model binding type-hints (`Resource $resource`) match route param name.
- Protect mass assignment via `$fillable`.
- Use transactions if multiple DB operations must succeed together.
- Use authorization/policies for access control.

## Quick Commands
- Make model + migration + factory + seeder:
  ```
  php artisan make:model Resource -mfs
  ```
- Make controller (resource):
  ```
  php artisan make:controller ResourceController --resource --model=Resource
  ```
