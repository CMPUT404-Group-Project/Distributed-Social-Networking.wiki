# AJAX Documentation

Our application uses AJAX in a few places in order to fetch posts and images. All AJAX requests are performed asynchronously (non-blocking) to provide a better user experience.

## Homepage

On the homepage, we make an AJAX request to our API whenever the user clicks on the 'Explore' tab. A GET request is made to the [/api/posts/foreign](http://dsnfof.herokuapp.com/api/posts/foreign) endpoint which returns our cached list of foreign posts in HTML format. This makes inserting the returned posts into the document easy, as we simply set a container element's innerHTML attribute to the HTML returned from the endpoint.

In addition to pulling foreign posts, we also use AJAX on the homepage to retrieve embedded images for all markdown posts in both the main stream and the 'explore' stream. Iterating over every markdown post on the page, we make a POST request to our [/api/posts/getimage](http://dsnfof.herokuapp.com/api/posts/getimage) endpoint for each embedded image which returns a base64 encoded image string. The current user's display name and the image's unlisted post URL are sent as the request body. If the current user has permission to view an image, the image _src_ attribute in the post will be set to the image's base64 string. If the current user _doesn't_ have permission to view an image, a placeholder image is inserted in its place.

## Post / Author Details Page

The post and author detail pages use AJAX to retrieve embedded images for all markdown posts on the page using the same method as the homepage.