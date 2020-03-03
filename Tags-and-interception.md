Each `produce` can be intercepted by `tag-interceptors`.

The `tag-interceptors` are defined in the [Area Base Options](https://github.com/alfnielsen/redux-area/wiki/Area-Base-Options) and/or the [Area Options](https://github.com/alfnielsen/redux-area/wiki/Area-Options).

As a second argument for all `add` and `addFetch` method, you can add tags. 

Each method will the intercepted by any matching `tag-interceptors`.


### Standard tags

There are a couple of build in tags that are added automatically:

|     Tag   |  Auto Added to..               | Intercepted in standard areas: |
|:----------|--------------------------------|-------------|
| 'All'     | ..all methods                  | No |
| 'Normal'  | ..all methods using `add`      | No |
| 'Fetch'   | ..all methods using `addFetch` | No |
| 'Request' | ..the `request` producer in `addFetch` | FetchAreaBase |
| 'Success' | ..the `success` producer in `addFetch` | FetchAreaBase |
| 'Failure' | ..the `failure` producer in `addFetch` | FetchAreaBase |
