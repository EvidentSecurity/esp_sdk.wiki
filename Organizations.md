## Actions

- [List](#list)
- [Show](#show)
- [Update](#update)

## List

List your organization's information.

#### Example

```ruby
api.organizations.list
> [
    {
        "id" => 1,
      "name" => "Test",
    }
  ]
```

## Show

Show your organizations information. Same as List just returns the object instead of an array with the object.

#### Parameters

Name | Type	| Description
---- | ---- | -----------
id  | integer | **Required.** The ID of your organization.

#### Example

```ruby
api.organizations.show(id: 1)
> {
      "id" => 1,
    "name" => "Test"
  }
```

## Update

Update your organizations name

#### Parameters

Name | Type	| Description
---- | ---- | -----------
id  | integer | **Required.** The ID of your organization.
name  | string | **Required.** The new name for your organization.

#### Example

```
api.organizations.update(id: 1, name: 'Updated Name')
> {
      "id" => 1,
    "name" => "Updated Name"
  }
```
