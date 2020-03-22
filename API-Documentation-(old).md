# Posts

## Getting Public Posts -- /api/posts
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
## Creating Posts -- /api/posts/<post_id>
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

## Updating Posts -- /api/posts/<post_id>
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
## Deleting a Post -- /api/posts/post_id
A post can be deleted via a DELETE request. If the delete is successful it will return:
```
{
	"query": "deletePost",
	"success": True,
	"message": 'Deleted post with id ___ and ___ comments"
}
```
If the post cannot be found, a 404 is returned.

## Getting all Posts visible for the authenticated user -- /api/author/posts
Getting a list of all Posts visible for the currently authenticated user can be done by sending a GET request to `/api/author/posts`. Authentication is done currently by HTTP Basic Auth, using an author's displayName and password to log in (like on the site). If properly authenticated, it will return a list of all public posts on the server, all posts made by the author that has authenticated, and any posts marked as private but shared with the author. If the user is not authenticated, we return a list of public posts. This is formatted the same as `/api/posts`.
```
{
    "query": "posts",
    "count": 12,
    "size": "2",
    "next": "http://127.0.0.1:8001/api/author/posts?size=2&page=1",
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
            "published": "2020-03-06T23:07:07+0000",
            "visibility": "PUBLIC",
            "id": "fcc7d734-23c7-43f6-b42d-726af78938b4",
            "visibleTo": [],
            "unlisted": false,
            "size": "2",
            "count": 4,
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
                    "published": "2020-03-06T23:11:21+0000",
                    "id": "de305d54-75b4-431b-adb2-eb6b9e546012"
                }
            ]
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
            "published": "2020-03-06T23:04:33+0000",
            "visibility": "PUBLIC",
            "id": "fcc7d734-23c7-43f6-b42d-726af78938bd",
            "visibleTo": [],
            "unlisted": false,
            "size": "2",
            "count": 0,
            "next": "http://127.0.0.1:8001/api/posts/fcc7d734-23c7-43f6-b42d-726af78938bd/comments",
            "comments": []
        }
    ]
}
```

## Getting the posts of a specific author -- /api/author/<author_uuid>/posts
Sending a GET request to `/api/author/<author_uuid>/posts` will return the posts created by the specified author that you are currently authorized to see. Auth is done via HTTP Basic Auth, using displayName and password of an author. If no auth is added, a list of the author's publicly available posts will be returned. In the example below, I am authenticated as the user with the ID `https://dsnfof.herokuapp.com/33ea66ee996341fdb63cb519b269eadf`
```
{
    "query": "posts",
    "count": 2,
    "size": 50,
    "posts": [
        {
            "title": "Jim's Private Post",
            "source": "http://google.com",
            "origin": "http://newsource.com",
            "description": "This one is private",
            "contentType": "text/plain",
            "content": "Private post contents",
            "author": {
                "id": "http://127.0.0.1:8000/author/5696079aa70548a38d4da0c2b92b944c",
                "host": "http://127.0.0.1:8000/",
                "displayName": "JimAuthorson",
                "url": "http://127.0.0.1:8000/author/5696079aa70548a38d4da0c2b92b944c",
                "github": ""
            },
            "categories": [
                "jim",
                "authorson"
            ],
            "published": "2020-03-10T00:37:48+0000",
            "visibility": "PRIVATE",
            "id": "74d60150-c901-44fc-a7e0-cab9258d79c3",
            "visibleTo": [
                "https://dsnfof.herokuapp.com/33ea66ee996341fdb63cb519b269eadf"
            ],
            "unlisted": false,
            "size": 50,
            "count": 0,
            "next": "http://127.0.0.1:8001/api/posts/74d60150-c901-44fc-a7e0-cab9258d79c3/comments",
            "comments": []
        },
        {
            "title": "Jim's Public Post",
            "source": "http://google.com",
            "origin": "http://newsource.com",
            "description": "This one is a public post by Jim",
            "contentType": "text/plain",
            "content": "This is the content of the post.",
            "author": {
                "id": "http://127.0.0.1:8000/author/5696079aa70548a38d4da0c2b92b944c",
                "host": "http://127.0.0.1:8000/",
                "displayName": "JimAuthorson",
                "url": "http://127.0.0.1:8000/author/5696079aa70548a38d4da0c2b92b944c",
                "github": ""
            },
            "categories": [
                "jim",
                "authorson"
            ],
            "published": "2020-03-10T00:37:14+0000",
            "visibility": "PUBLIC",
            "id": "737b6661-3af2-4824-9d2d-b3d5ab922278",
            "visibleTo": [],
            "unlisted": false,
            "size": 50,
            "count": 0,
            "next": "http://127.0.0.1:8001/api/posts/737b6661-3af2-4824-9d2d-b3d5ab922278/comments",
            "comments": []
        }
    ]
}
```
# Comments

## Getting Comments -- /api/posts/<post_id>/comments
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
## Adding Comments -- /api/posts/<post_id>/comments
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

# Friends
## Getting the friends of an Author -- /api/author/<author_uuid>/friends
Sending a GET request to `/api/author/<author_uuid>/friends` will retrieve a list of all of the specified author's friends:
```
{
    "query": "friends",
    "authors": [
        "https://dsnfof.herokuapp.com/33ea66ee996341fdb63cb519b269eadf"
    ]
}
```
You can also send a POST to check which in a list of people are friends of an author. For example, sending

```
{
	"query":"friends",
	"author":"http://dsnfof.herokuapp.com/33ea66ee996341fdb63cb519b269eadf",
	"authors": [
	    "https://dsnfof.herokuapp.com/33ea66ee996341fdb63cb519b269eadf",
	    "http://127.0.0.1:8000/author/5696079aa70548a38d4da0c2b92b944c"

        ]
}
```
returns the following along with a 200 OK response code
```
{
    "query": "friends",
    "author": "https://dsnfof.herokuapp.com/33ea66ee996341fdb63cb519b269eadf",
    "authors": [
        "http://127.0.0.1:8000/author/5696079aa70548a38d4da0c2b92b944c"
    ]
}
```
indicating only one of the authors that was asked about was friends with the specified author.

## Checking if two authors are friends -- /api/author/author1_uuid/friends/author2_id
Given two authors, author1 and author2, returns whether or not they are friends with a response formatted like:
```
{	"query":"friends",
        "authors":[
            "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
            "http://127.0.0.1:5454/author/ae345d54-75b4-431b-adb2-fb6b9e547891"
        ],
        "friends": true
}
```
with a 200 OK.

This is done via a GET request to `/api/author/[1]/friends/[2]` where `[1]` and `[2]` are the following:
* [1] is the UUID of the first author. This means we take the id of the first author, which is a full url, and strip everything except for the UUID of the author. For example, `http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013` will be stripped to `de305d54-75b4-431b-adb2-eb6b9e546013`
* [2] is the ID of the second author, **NOT** UUID. The HTTP header (http://) **MUST** be removed. For example,
`http://127.0.0.1:5454/author/ae345d54-75b4-431b-adb2-fb6b9e547891` will be stripped to `127.0.0.1:5454/author/ae345d54-75b4-431b-adb2-fb6b9e547891`

Failure to format in this way will not return the desired response. If the two authors are not friends, the response above will look identical, but `friends` will be set to False.

## Sending a friend request -- /api/friendrequest
Sending a friend request can be done via a POST to /api/friendrequest with the following format:
```
{
	"query":"friendrequest",
	"author": {
		"id":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
		"host":"http://127.0.0.1:5454/",
		"displayName":"Greg Johnson"
                "url":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
	},
	"friend": {
		"id":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e637281",
		"host":"http://127.0.0.1:5454/",
		"displayName":"Lara Croft",
                "url":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",

	}
}
```
where we are sending a friend request to Lara Croft on behalf of Greg Johnson. If a friend request does not already exist, the following response with a 200 OK will be sent:
```
{
    "query": "friendrequest",
    "success": True,
    "message": "Friend request to Lara Croft has been sent"
}
```
If the body is incorrectly formatted, or the users are friends/the friend request is already stored in the system, a similar response indicating that it has failed will be sent along with an appropriate reason along with a 400 status code.

# Author
## Getting an author -- /api/author/author_uuid
Sending a GET request to `/api/author/{author_uuid}` will return a 200 status code and the author object serialized as JSON:
```
{
    "author": {
        "id": "http://127.0.0.1:8000/author/b1c7bfb6d6b947c8ac3aaa219d72cce4",
        "displayName": "FrankAuthorson",
        "firstName": "Frank",
        "lastName": "Authorson",
        "email": "frankauthorson@gmail.com",
        "url": "http://127.0.0.1:8000/author/b1c7bfb6d6b947c8ac3aaa219d72cce4",
        "host": "http://127.0.0.1:8000/",
        "github": ""
    }
}
```
Sending a request with a nonexistent UUID will return a 404.