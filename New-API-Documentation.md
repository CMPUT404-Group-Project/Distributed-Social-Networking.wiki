# Posts
**URL**: `https://dsnfof.herokuapp.com/api/posts`

**Methods**: GET

**Details**: Returns a paginated list of publicly available Posts originating from this server, along with their authors and comments.

**Parameters**: `page` for page number, `size` for page size

**Basic Auth Supported**: None required

<details>
<summary><strong>GET Details</strong> </summary>
<p>

`http://dsnfof.herokuapp.com/api/posts?size=2&page=1` returns
```
{
    "query": "posts",
    "count": 3,
    "size": "2",
    "previous": "http://dsnfof.herokuapp.com/api/posts?size=2&page=0",
    "posts": [
        {
            "title": "Jim's Third Public Post",
            "source": "http://dsnfof.herokuapp.com/posts/c93a6b14-ee08-43af-bd41-623c6bbcc199",
            "origin": "http://dsnfof.herokuapp.com/posts/c93a6b14-ee08-43af-bd41-623c6bbcc199",
            "description": "This is my third public post!",
            "contentType": "text/plain",
            "content": "A New public post!",
            "author": {
                "id": "http://dsnfof.herokuapp.com/author/71eedd37451648b79e72599a18460c83",
                "host": "http://dsnfof.herokuapp.com/",
                "displayName": "JimAuthorson",
                "url": "http://dsnfof.herokuapp.com/author/71eedd37451648b79e72599a18460c83",
                "github": ""
            },
            "categories": [
                "public",
                "post"
            ],
            "published": "2020-03-09T13:09:04+0000",
            "visibility": "PUBLIC",
            "id": "c93a6b14-ee08-43af-bd41-623c6bbcc199",
            "visibleTo": [],
            "unlisted": false,
            "count": 0,
            "next": "http://dsnfof.herokuapp.com/api/posts/c93a6b14-ee08-43af-bd41-623c6bbcc199/comments",
            "comments": []
        }
    ]
}
```
</p>
</details>

------
**URL**: `http://dsnfof.herokuapp.com/api/posts/{post_id}`

**Methods**: GET, PUT, POST, DELETE

**Details**: A detailed view of a Post object, along with the author and list of comments. Can be retrieved, updated, created, or deleted.

**Parameters**: None

**Basic Auth Required**: YES, either local user credentials or server credentials

<details>
<summary><strong>GET Details</strong> </summary>
<p>

`http://dsnfof.herokuapp.com/posts/1f7fc834-4fa1-45f8-89cd-453354b72fd7`, authenticated with Basic Auth either as a local Author with permissions to see the post or as an external server with users who have permissions to see the post, returns
```
{
    "query": "posts",
    "count": 1,
    "size": 50,
    "posts": [
        {
            "title": "First Post",
            "source": "http://dsnfof.herokuapp.com/posts/1f7fc834-4fa1-45f8-89cd-453354b72fd7",
            "origin": "http://dsnfof.herokuapp.com/posts/1f7fc834-4fa1-45f8-89cd-453354b72fd7",
            "description": "Testing Posts",
            "contentType": "text/plain",
            "content": "This is my first post for CMPUT 404 project!\r\n\r\nEdit: Thanks for the gold!",
            "author": {
                "id": "http://dsnfof.herokuapp.com/author/51bc8e3413ea4e62a6ab93c58032bfd1",
                "host": "http://dsnfof.herokuapp.com/",
                "displayName": "Ken",
                "url": "http://dsnfof.herokuapp.com/author/51bc8e3413ea4e62a6ab93c58032bfd1",
                "github": ""
            },
            "categories": [
                "test"
            ],
            "published": "2020-03-13T19:52:49+0000",
            "visibility": "PUBLIC",
            "id": "1f7fc834-4fa1-45f8-89cd-453354b72fd7",
            "visibleTo": [],
            "unlisted": false,
            "count": 2,
            "next": "http://dsnfof.herokuapp.com/api/posts/1f7fc834-4fa1-45f8-89cd-453354b72fd7/comments",
            "comments": [
                {
                    "author": {
                        "id": "http://dsnfof.herokuapp.com/author/71eedd37451648b79e72599a18460c83",
                        "host": "http://dsnfof.herokuapp.com/",
                        "displayName": "JimAuthorson",
                        "url": "http://dsnfof.herokuapp.com/author/71eedd37451648b79e72599a18460c83",
                        "github": ""
                    },
                    "comment": "Sick!",
                    "contentType": "text/plain",
                    "published": "2020-03-13T21:57:46+0000",
                    "id": "96d3db37-59d5-4a0c-8fbc-b35d9fdeee76"
                },
                {
                    "author": {
                        "id": "http://dsnfof.herokuapp.com/author/51bc8e3413ea4e62a6ab93c58032bfd1",
                        "host": "http://dsnfof.herokuapp.com/",
                        "displayName": "Ken",
                        "url": "http://dsnfof.herokuapp.com/author/51bc8e3413ea4e62a6ab93c58032bfd1",
                        "github": ""
                    },
                    "comment": "Very cool",
                    "contentType": "text/plain",
                    "published": "2020-03-13T19:53:09+0000",
                    "id": "101b1705-dd57-4ceb-9113-e102f78a4369"
                }
            ]
        }
    ]
}
```
If the user/server is not authorized to see this post, it will return along with a 401:
```
{
    "query": "posts",
    "success": False,
    "message": "You are not authenticated to see this post."
}
```
</p>
</details>
<details>
<summary><strong>PUT Details</strong> </summary>
<p>

A PUT to `http://dsnfof.herokuapp.com/api/posts/1f7fc834-4fa1-45f8-89cd-453354b72fd7` with a body formatted like:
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
Will attempt to update the post at the URI. If successful, returns with status code 200 OK
```
{
    "query": "updatePost",
    "success": true,
    "message": "Post Updated"
}
```
If unsuccessful, will return message like
```
{
    "query": "updatePost",
    "success": false,
    "message": "Body is incorrectly formatted."
}
```
with different codes and messages depending on the reason of failure:

| Status Code | Message | Reason |
|-----------|-----------|----|
| 400 | {list of serialization errors} | Could not update the Post as some fields fail with the serialization process. | 
| 400 | Body is incorrectly formatted. | Body is not formatted as specified. |
| 400 | Must be of type application/json. | Content-Type was not set to application/json. |


</p>
</details>

<details>
<summary><strong>POST Details</strong> </summary>
<p>

A POST to `http://dsnfof.herokuapp.com/api/posts/8bc45229-6c84-4ddd-9f72-6a2b7058a733` with a body formatted like:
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
will attempt to create a Post at that URI. If successful, it will return along with a 201 CREATED 
```
{
    "query": "addPost",
    "success": true,
    "message": "Post Added"
}
```
If unsuccessful, will return a response similar to:
```
{
    "query": "addPost",
    "success": false,
    "message": "Post ID already exists."
}
```
with various status codes and messages depending on the error.
| Status Code | Message | Reason |
|-----------|-----------|----|
| 400 | {list of serialization errors} | Could not update the Post as some fields fail with the serialization process. | 
| 400 | Body is incorrectly formatted. | Body is not formatted as specified. |
| 400 | Must be of type application/json. | Content-Type was not set to application/json. |
| 403 | Post ID already exists. | There already exists a Post at this URI, updating should be done via PUT. |

</p>
</details>

<details>
<summary><strong>DELETE Details</strong> </summary>
<p>

A DELETE sent to `http://dsnfof.herokuapp.com/api/posts/1f7fc834-4fa1-45f8-89cd-453354b72fd7` will return with a 200 OK
```
{
	"query": "deletePost",
	"success": True,
	"message": 'Deleted post with id ___ and ___ comments"
}
```
A 404 is returned if the Post cannot be found.

</p>
</details>

------
**URL**: `http://dsnfof.herokuapp.com/api/author/posts`

**Methods**: GET

**Details**: Returns a paginated list of Posts originating from this server that the current user or server is permitted to see, along with their authors and comments.

**Parameters**: `page` for page number, `size` for page size

**Basic Auth Required**: OPTIONAL, either local user credentials or server credentials are supported. No authentication will return a list of public posts.

<details>
<summary><strong>GET Details</strong> </summary>
<p>

Sending a GET to `http://dsnfof.herokuapp.com/api/author/posts?size=1&page=1`, authenticated with Basic Auth either as a local Author or as an external server, returns with a 200 OK:
```
{
    "query": "posts",
    "count": 3,
    "size": "1",
    "next": "http://dsnfof.herokuapp.com/api/author/posts?size=1&page=2",
    "previous": "http://dsnfof.herokuapp.com/api/author/posts?size=1&page=0",
    "posts": [
        {
            "title": "First Post",
            "source": "http://dsnfof.herokuapp.com/posts/1f7fc834-4fa1-45f8-89cd-453354b72fd7",
            "origin": "http://dsnfof.herokuapp.com/posts/1f7fc834-4fa1-45f8-89cd-453354b72fd7",
            "description": "Testing Posts",
            "contentType": "text/plain",
            "content": "This is my first post for CMPUT 404 project!\r\n\r\nEdit: Thanks for the gold!",
            "author": {
                "id": "http://dsnfof.herokuapp.com/author/51bc8e3413ea4e62a6ab93c58032bfd1",
                "host": "http://dsnfof.herokuapp.com/",
                "displayName": "Ken",
                "url": "http://dsnfof.herokuapp.com/author/51bc8e3413ea4e62a6ab93c58032bfd1",
                "github": ""
            },
            "categories": [
                "test"
            ],
            "published": "2020-03-13T19:52:49+0000",
            "visibility": "PUBLIC",
            "id": "1f7fc834-4fa1-45f8-89cd-453354b72fd7",
            "visibleTo": [],
            "unlisted": false,
            "count": 2,
            "next": "http://dsnfof.herokuapp.com/api/posts/1f7fc834-4fa1-45f8-89cd-453354b72fd7/comments",
            "comments": [
                {
                    "author": {
                        "id": "http://dsnfof.herokuapp.com/author/71eedd37451648b79e72599a18460c83",
                        "host": "http://dsnfof.herokuapp.com/",
                        "displayName": "JimAuthorson",
                        "url": "http://dsnfof.herokuapp.com/author/71eedd37451648b79e72599a18460c83",
                        "github": ""
                    },
                    "comment": "Sick!",
                    "contentType": "text/plain",
                    "published": "2020-03-13T21:57:46+0000",
                    "id": "96d3db37-59d5-4a0c-8fbc-b35d9fdeee76"
                }
            ]
        }
    ]
}
```
</p>
</details>

------
**URL**: `http://dsnfof.herokuapp.com/api/author/{author_uuid}/posts`

**Methods**: GET

**Details**: Returns a paginated list of Posts originating from the specified author that the current user or server is permitted to see, along with their authors and comments.

**Parameters**: `page` for page number, `size` for page size

**Basic Auth Required**: OPTIONAL, either local user credentials or server credentials are supported. No authentication will return a list of the author's public posts.

<details>
<summary><strong>GET Details</strong> </summary>
<p>

Sending a GET to `http://dsnfof.herokuapp.com/api/author/51bc8e3413ea4e62a6ab93c58032bfd1/posts`, authenticated with Basic Auth either as a local Author or as an external server, returns with a 200 OK:
```
{
    "query": "posts",
    "count": 1,
    "size": 50,
    "posts": [
        {
            "title": "First Post",
            "source": "http://dsnfof.herokuapp.com/posts/1f7fc834-4fa1-45f8-89cd-453354b72fd7",
            "origin": "http://dsnfof.herokuapp.com/posts/1f7fc834-4fa1-45f8-89cd-453354b72fd7",
            "description": "Testing Posts",
            "contentType": "text/plain",
            "content": "This is my first post for CMPUT 404 project!\r\n\r\nEdit: Thanks for the gold!",
            "author": {
                "id": "http://dsnfof.herokuapp.com/author/51bc8e3413ea4e62a6ab93c58032bfd1",
                "host": "http://dsnfof.herokuapp.com/",
                "displayName": "Ken",
                "url": "http://dsnfof.herokuapp.com/author/51bc8e3413ea4e62a6ab93c58032bfd1",
                "github": ""
            },
            "categories": [
                "test"
            ],
            "published": "2020-03-13T19:52:49+0000",
            "visibility": "PUBLIC",
            "id": "1f7fc834-4fa1-45f8-89cd-453354b72fd7",
            "visibleTo": [],
            "unlisted": false,
            "count": 2,
            "next": "http://dsnfof.herokuapp.com/api/posts/1f7fc834-4fa1-45f8-89cd-453354b72fd7/comments",
            "comments": [
                {
                    "author": {
                        "id": "http://dsnfof.herokuapp.com/author/71eedd37451648b79e72599a18460c83",
                        "host": "http://dsnfof.herokuapp.com/",
                        "displayName": "JimAuthorson",
                        "url": "http://dsnfof.herokuapp.com/author/71eedd37451648b79e72599a18460c83",
                        "github": ""
                    },
                    "comment": "Sick!",
                    "contentType": "text/plain",
                    "published": "2020-03-13T21:57:46+0000",
                    "id": "96d3db37-59d5-4a0c-8fbc-b35d9fdeee76"
                },
                {
                    "author": {
                        "id": "http://dsnfof.herokuapp.com/author/51bc8e3413ea4e62a6ab93c58032bfd1",
                        "host": "http://dsnfof.herokuapp.com/",
                        "displayName": "Ken",
                        "url": "http://dsnfof.herokuapp.com/author/51bc8e3413ea4e62a6ab93c58032bfd1",
                        "github": ""
                    },
                    "comment": "Very cool",
                    "contentType": "text/plain",
                    "published": "2020-03-13T19:53:09+0000",
                    "id": "101b1705-dd57-4ceb-9113-e102f78a4369"
                }
            ]
        }
    ]
}
```

</p>
</details>

-----
# Comments
**URL**: `http://dsnfof.herokuapp.com/api/posts/{post_id}/comments`

**Methods**: GET, POST

**Details**: Returns a paginated list of Comments for the specified post.

**Parameters**: `page` for page number, `size` for page size

**Basic Auth Required**: None CURRENTLY, Auth will be optional in the future.
<details>
<summary><strong>GET Details</strong> </summary>
<p>

A GET sent to `https://dsnfof.herokuapp.com/api/posts/1f7fc834-4fa1-45f8-89cd-453354b72fd7/comments` will return with a 200

```
{
    "query": "comments",
    "count": 2,
    "size": 50,
    "comments": [
        {
            "author": {
                "id": "http://dsnfof.herokuapp.com/author/71eedd37451648b79e72599a18460c83",
                "host": "http://dsnfof.herokuapp.com/",
                "displayName": "JimAuthorson",
                "url": "http://dsnfof.herokuapp.com/author/71eedd37451648b79e72599a18460c83",
                "github": ""
            },
            "comment": "Sick!",
            "contentType": "text/plain",
            "post_id": "1f7fc834-4fa1-45f8-89cd-453354b72fd7",
            "published": "2020-03-13T21:57:46+0000",
            "id": "96d3db37-59d5-4a0c-8fbc-b35d9fdeee76"
        },
        {
            "author": {
                "id": "http://dsnfof.herokuapp.com/author/51bc8e3413ea4e62a6ab93c58032bfd1",
                "host": "http://dsnfof.herokuapp.com/",
                "displayName": "Ken",
                "url": "http://dsnfof.herokuapp.com/author/51bc8e3413ea4e62a6ab93c58032bfd1",
                "github": ""
            },
            "comment": "Very cool",
            "contentType": "text/plain",
            "post_id": "1f7fc834-4fa1-45f8-89cd-453354b72fd7",
            "published": "2020-03-13T19:53:09+0000",
            "id": "101b1705-dd57-4ceb-9113-e102f78a4369"
        }
    ]
}
```

</p>
</details>
<details>

<summary><strong>POST Details</strong> </summary>
<p>

A POST to `https://dsnfof.herokuapp.com/api/posts/1f7fc834-4fa1-45f8-89cd-453354b72fd7/comments` with a body formatted like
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
Will attempt to add a comment to the Post. If it successful, it returns with a 201
```
{
    "query": "addComment",
    "success": true,
    "message": "Comment Added"
}
```
If it is unsuccessful, it will return a message like 
```
{
    "query": "addComment",
    "success": false,
    "message": "Comment ID already exists."
}
```
Along with different status codes and messages:
| Status Code | Message | Reason |
|-----------|-----------|----|
| 400 | {list of serialization errors} | Could not add the Comment as some fields fail with the serialization process. | 
| 400 | Body is incorrectly formatted. | Body is not formatted as specified. |
| 400 | Must be of type application/json. | Content-Type was not set to application/json. |
| 403 | Comment ID already exists. | Comment ID is already in use. |

</p>
</details>
