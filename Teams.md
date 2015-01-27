## Actions

- [List](#list)
- [Show](#show)
- [Create](#create)
- [Update](#update)
- [Destroy](#destroy)

## List

List a pageable response of 25 records per page.

#### Example

```ruby
api.teams.list
> [
    {
                       "id" => 1,
      "sub_organization_id" => 1,
                     "name" => "Evident",
               "created_at" => "2014-06-23T18:53:25.552Z",
               "updated_at" => "2014-06-23T18:53:25.552Z",
          "organization_id" => 1,
               "deleted_at" => nil
    }
  ]
```

## Show

Show a specific team

#### Parameters

Name | Type	| Description
---- | ---- | -----------
id  | integer | **Required.** The ID of the team.

#### Example

```ruby
api.teams.show(id: 1)
> {
                     "id" => 1,
    "sub_organization_id" => 1,
                   "name" => "Evident",
             "created_at" => "2014-06-23T18:53:25.552Z",
             "updated_at" => "2014-06-23T18:53:25.552Z",
        "organization_id" => 1,
             "deleted_at" => nil
  }
```

## Create

Create a new team

#### Parameters

Name | Type	| Description
---- | ---- | -----------
id  | integer | **Required.** The ID of the team.
sub_organization_id  | integer | **Required.** The sub organization id  this team should belong to.
name  | string | **Required.** The name of the team.

#### Example

```ruby
api.teams.create(name: 'testing', sub_organization_id: 1)
> {
                     "id" => 52,
    "sub_organization_id" => 1,
                   "name" => "testing",
             "created_at" => "2014-09-24T18:51:28.517Z",
             "updated_at" => "2014-09-24T18:51:28.517Z",
        "organization_id" => 1,
             "deleted_at" => nil
  }
```

## Update

Update a team

#### Parameters

Name | Type	| Description
---- | ---- | -----------
id  | integer | **Required.** The ID of the team.
name  | string | **Required.** The new name of the team.

#### Example

```ruby
api.teams.update(id: 52, name: 'New Name')
> {
                     "id" => 52,
    "sub_organization_id" => 1,
                   "name" => "New Name",
             "created_at" => "2014-09-24T18:51:28.517Z",
             "updated_at" => "2014-09-24T18:53:20.313Z",
        "organization_id" => 1,
               "deleted_at" => nil
  }
```

## Destroy

Destroy a team.

** Note this will destroy any external accounts and reports under it. **

#### Parameters

Name | Type	| Description
---- | ---- | -----------
id  | integer | **Required.** The ID of the team.

#### Example

```ruby
api.teams.destroy(id: 52)
> {
    "success" => "New Name has been destroyed"
  }
```
