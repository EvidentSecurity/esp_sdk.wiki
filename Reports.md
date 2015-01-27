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

#### Example

```ruby
api.reports.show(id: 130)
> {
      "report" => 130,
  "created_at" => "2014-08-06T19:59:57.540Z",
        "team" => "Evident",
      "alerts" => [
        {
                    "signature" => "Sss Global Any Bucket Permissions",
                       "status" => "fail",
                       "region" => "us_east_1",
             "external_account" => "Development",
                   "identifier" => "AWS:SSS-008",
                   "risk_level" => "Low",
                      "service" => "SSS",
                  "description" => "Check if S3 buckets have any global permissions enabled",
                   "resolution" => "This signature is under active development.",
          "related_information" => {
                      "message" => "A permission is granted to Everyone on the 'evident-prod' bucket",
                       "bucket" => "evident-prod",
              "deep_inspection" => nil
        }
      },
  }
```
