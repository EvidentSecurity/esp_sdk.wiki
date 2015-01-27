This end point lists the services that identify which service a signature or custom signature was written for.

## Actions

- [List](#list)

## List

#### Example

```ruby
api.services.list
> [
    {
              "id" => 5,
            "name" => "S3",
            "code" => "SSS",
      "created_at" => "2014-07-15T16:45:43.457Z",
      "updated_at" => "2014-07-15T16:45:43.457Z"
    }
  ]
```

## Show

Show a specific service.

#### Parameters

Name | Type	| Description
---- | ---- | -----------
id  | integer | **Required.** The ID of the service

#### Example

```ruby
api.services.show(id: 5)
> {
            "id" => 5,
          "name" => "S3",
          "code" => "SSS",
    "created_at" => "2014-07-15T16:45:43.457Z",
    "updated_at" => "2014-07-15T16:45:43.457Z"
  }
```
