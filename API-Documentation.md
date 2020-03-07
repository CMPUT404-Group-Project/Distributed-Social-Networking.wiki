# Posts

## Getting Posts
Making a GET request to `/api/posts` will return a JSON object containing a list of all publicly available Posts on the server. Making a GET request to `api/posts/<post_id>` will return a JSON object with the same formatted list containing that one Post. Requests can contain `size` and `page` parameters and will paginate the results appropriately.
```
{
    "query": "posts",
    "count": 11,
    "size": "2",
    "next": "http://127.0.0.1:8001/api/posts?size=2&page=1",
    "posts": [
        {
            "title": "This one was made via a post!",
            "source": "http://google.com/fakeurl",
            "origin": "http://google.com/origin-of-post",
            "description": "This post is about cheese",
            "contentType": "text/plain",
            "content": "Wow what an amazing and insightful post this is",
            "author": {
                "id": "e078371297894d2ea477c121a1f1d21d",
                "host": "https://dsnfof.herokuapp.com/",
                "displayName": "newauthor",
                "url": "https://dsnfof.herokuapp.com/author/e078371297894d2ea477c121a1f1d21d",
                "github": ""
            },
            "categories": [
                "first",
                "second"
            ],
            "published": "2020-03-06T23:10:12+0000",
            "visibility": "PUBLIC",
            "id": "fcc7d734-23c7-43f6-b42d-726af78938b2",
            "visibleTo": [],
            "unlisted": false,
            "size": "2",
            "count": 0,
            "next": "http://127.0.0.1:8001/api/posts/fcc7d734-23c7-43f6-b42d-726af78938b2/comments",
            "comments": []
        },
        {
            "title": "This one was made via a post!",
            "source": "http://google.com/fakeurl",
            "origin": "http://google.com/origin-of-post",
            "description": "This post is about cheese",
            "contentType": "text/plain",
            "content": "Wow what an amazing and insightful post this is",
            "author": {
                "id": "e078371297894d2ea477c121a1f1d21d",
                "host": "https://dsnfof.herokuapp.com/",
                "displayName": "newauthor",
                "url": "https://dsnfof.herokuapp.com/author/e078371297894d2ea477c121a1f1d21d",
                "github": ""
            },
            "categories": [
                "first",
                "second"
            ],
            "published": "2020-03-06T23:07:07+0000",
            "visibility": "PUBLIC",
            "id": "fcc7d734-23c7-43f6-b42d-726af78938b4",
            "visibleTo": [],
            "unlisted": false,
            "size": "2",
            "count": 3,
            "next": "http://127.0.0.1:8001/api/posts/fcc7d734-23c7-43f6-b42d-726af78938b4/comments",
            "comments": [
                {
                    "author": {
                        "id": "e078371297894d2ea477c121a1f1d21d",
                        "host": "https://dsnfof.herokuapp.com/",
                        "displayName": "newauthor",
                        "url": "https://dsnfof.herokuapp.com/author/e078371297894d2ea477c121a1f1d21d",
                        "github": ""
                    },
                    "comment": "Sick Olde English",
                    "contentType": "text/markdown",
                    "published": "2020-03-06T23:11:21+0000",
                    "id": "de305d54-75b4-431b-adb2-eb6b9e546012"
                },
                {
                    "author": {
                        "id": "e078371297894d2ea477c121a1f1d21d",
                        "host": "https://dsnfof.herokuapp.com/",
                        "displayName": "newauthor",
                        "url": "https://dsnfof.herokuapp.com/author/e078371297894d2ea477c121a1f1d21d",
                        "github": ""
                    },
                    "comment": "Sick Olde English",
                    "contentType": "text/markdown",
                    "published": "2020-03-06T23:15:19+0000",
                    "id": "de305d54-75b4-431b-adb2-eb6b9e546011"
                }
            ]
        }
    ]
}
```
## Creating Posts
Posts can be created with a POST to `/api/posts/<post_id>`. This post will be given the `<post_id>` in the URL, which must be a valid UUID. Posts must be sent via JSON with the following format:
```
{
	"query": "addPost",
	"post":{
		"author": {
                	"id": "e078371297894d2ea477c121a1f1d21d",
                	"host": "https://dsnfof.herokuapp.com/",
                	"displayName": "newauthor",
                	"url": "https://dsnfof.herokuapp.com/author/e078371297894d2ea477c121a1f1d21d",
                	"github": ""
            	},
		"title": "This UPDATED one was made via a post!",
		"source": "http://google.com/fakeurl",
		"origin": "http://google.com/origin-of-post",
		"description": "This post is about cheese",
		"contentType": "text/plain",
		"content": "Wow what an amazing and insightful post this is",
		"categories": ["first", "second"],
		"published": "2015-03-09T13:07:04+00:00",
		"visibility": "PUBLIC",
		"visibleTo": "",
		"unlisted": false

	}
}
```
If the Post is successfully created, it will return the following response, along with a 201 status code:
```
{
    "query": "addPost",
    "success": true,
    "message": "Post Added"
}
```
If an attempt to POST the Post to an existing Post URI is made, it will return the following response with a 403 error code:
``` 
{
    "query": "addPost",
    "success": false,
    "message": "Post ID already exists."
}
```
Updates to a Post can be made via PUT. If there are issues validating the post or the POST body is not properly formatted, a 400 status code and a similar JSON response are sent.

## Updating Posts
Posts can be updated via a PUT to `/api/posts/<post_id>`. It requires a JSON object with similar formatting to the above:
```
{
	"query": "updatePost",
	"post":{
		"author": {
                	"id": "e078371297894d2ea477c121a1f1d21d",
                	"host": "https://dsnfof.herokuapp.com/",
                	"displayName": "newauthor",
                	"url": "https://dsnfof.herokuapp.com/author/e078371297894d2ea477c121a1f1d21d",
                	"github": ""
            	},
		"title": "This UPDATED one was made via a post!",
		"source": "http://google.com/fakeurl",
		"origin": "http://google.com/origin-of-post",
		"description": "This post is about cheese",
		"contentType": "text/plain",
		"content": "Wow what an amazing and insightful post this is",
		"categories": ["first", "second"],
		"published": "2015-03-09T13:07:04+00:00",
		"visibility": "PUBLIC",
		"visibleTo": "",
		"unlisted": false

	}
}
``` 
If the update is successful, it returns the following response with a 200 status code:
```
{
    "query": "updatePost",
    "success": true,
    "message": "Post Updated"
}
```
If the validation fails or the PUT body is not parseable, it returns a response similar to this with a 400 status code:
```
{
    "query": "updatePost",
    "success": false,
    "message": "Body is incorrectly formatted."
}
```

# Comments

## Getting Comments
Making a GET request to `/api/posts/<post_id>/comments` returns a list of all comments of that Post. Like getting the list of posts, pagination is supported via `page` and `size` URL parameters.
```
{
    "query": "comments",
    "count": 3,
    "size": 50,
    "comments": [
        {
            "author": {
                "id": "e078371297894d2ea477c121a1f1d21d",
                "host": "https://dsnfof.herokuapp.com/",
                "displayName": "newauthor",
                "url": "https://dsnfof.herokuapp.com/author/e078371297894d2ea477c121a1f1d21d",
                "github": ""
            },
            "comment": "Sick Olde English",
            "contentType": "text/markdown",
            "published": "2020-03-06T23:11:21+0000",
            "id": "de305d54-75b4-431b-adb2-eb6b9e546012"
        },
        {
            "author": {
                "id": "e078371297894d2ea477c121a1f1d21d",
                "host": "https://dsnfof.herokuapp.com/",
                "displayName": "newauthor",
                "url": "https://dsnfof.herokuapp.com/author/e078371297894d2ea477c121a1f1d21d",
                "github": ""
            },
            "comment": "Sick Olde English",
            "contentType": "text/markdown",
            "published": "2020-03-06T23:15:19+0000",
            "id": "de305d54-75b4-431b-adb2-eb6b9e546011"
        },
        {
            "author": {
                "id": "e078371297894d2ea477c121a1f1d21d",
                "host": "https://dsnfof.herokuapp.com/",
                "displayName": "newauthor",
                "url": "https://dsnfof.herokuapp.com/author/e078371297894d2ea477c121a1f1d21d",
                "github": ""
            },
            "comment": "Sick Olde English",
            "contentType": "text/markdown",
            "published": "2015-03-09T13:07:04+0000",
            "id": "de305d54-75b4-431b-adb2-eb6b9e546022"
        }
    ]
}
```
## Adding Comments
Comments can be added to a post via a POST request sent to `/api/posts/<post_id>/comments`. The JSON in the request body must be in the following format:
```
{
	"query": "addComment",
	"post":"http://whereitcamefrom.com/posts/zzzzz",
	"comment":{
	    "author": {
                "id": "e078371297894d2ea477c121a1f1d21d",
                "host": "https://dsnfof.herokuapp.com/",
                "displayName": "newauthor",
                "url": "https://dsnfof.herokuapp.com/author/e078371297894d2ea477c121a1f1d21d",
                "github": ""
            },
	   "comment":"Sick Olde English",
	   "contentType":"text/markdown",
	   "published":"2015-03-09T13:07:04+00:00",
	   "id":"de305d54-75b4-431b-adb2-eb6b9e546013"
	}
}
```

If the POST is successful, the server sends this response along with a 201 status code:
```
{
    "query": "addComment",
    "success": true,
    "message": "Comment Added"
}
```
If the specified ID already exists, the server sends this response along with a 403 status code:
```
{
    "query": "addComment",
    "success": false,
    "message": "Comment ID already exists."
}
```
Similar responses with a 400 status code are sent if validation of the comment fails, or if the request body cannot be parsed.
