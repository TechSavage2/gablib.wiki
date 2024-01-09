For gablib all you need to provide is either a `maxId` or `page` argument. But to 
understand what goes on under the hood, or if you want to send requests manually,
this is how it works:

There are two ways to paginate timeline or batch results, depending on the
timeline (and site,) using either `page` or `max_id` as query arguments.

Using `max_id`
--------------

When you receive a list of Status objects from a timeline, pick the ID from the
_last_ status in that list.

This is the id you use for max_id on the next request.

**Example**

First request:

```json
/api/v1/timeline/home?sort_by=newest

{id: 1, ..},
{id: 2, ..},
{id: 3, ..},
{id: 4, ..},
```

For the next request, use the last id, here 4, for `max_id`:

```json
/api/v1/timeline/home?sort_by=newest&max_id=4

{id: 5, ..},
{id: 6, ..},
{id: 7, ..},
{id: 8, ..},
```

Using `page`
------------

Page is another method you can use with some timelines. You simply increment the
page number for succeeding requests.

**Example**

First request, page defaults to 1:

```json
/api/v1/timeline/home?sort_by=newest

{id: 1, ..},
{id: 2, ..},
{id: 3, ..},
{id: 4, ..},
```

Increase by one for the next request:

```json
/api/v1/timeline/home?sort_by=newest&page=2

{id: 5, ..},
{id: 6, ..},
{id: 7, ..},
{id: 8, ..},
```
