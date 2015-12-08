## Actions

- [List](#list)
- [Show](#show)

## List

List a pageable response of 25 records per page.

#### Example

```ruby
api.reports.list
> [{
        "id" => 130,
    "created_at" => "2014-08-06T19:59:57.540Z",
          "team" => "Evident"
  }]
```

## Show
Show a specific report.

#### Parameters

Name | Type	| Description
---- | ---- | -----------
id  | integer | **Required.** The ID of the report

Note: Alerts are no longer available from this endpoint

#### Example

```ruby
api.reports.show(id: 130)
> {
      "report" => 130,
  "created_at" => "2014-08-06T19:59:57.540Z",
        "team" => "Evident",
        }
```
