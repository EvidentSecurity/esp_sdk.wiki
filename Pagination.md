## List Actions

The list actions on almost all of the endpoints are paginated. For those that are you have three options for navigating the pages.

### Current Page

Used after making a `list` request. Returns the current page without making another request.

```ruby
api.reports.current_page
```

### Next Page

Requests the next page and updates current_page with the next page results.

```ruby
api.reports.next_page
```

### Previous Page

Requests the previous page and updates current_page with the previous page results.

```ruby
api.reports.prev_page
```

## Show actions

### Current Record

Used after making a `show` request. Returns the current record without making another request.

```ruby
api.reports.current_record
```
