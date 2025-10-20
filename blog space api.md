## BlogSpace API overview
Blogspace is an api that allows you to create and manage your blog posts without needing to own a website or domain.
## Endpoint -URL
``` https://api.blogspace.com/posts```

### HTTP method 
POST
## Using postman
To create a new blog pist using postman:
1. open postman
2. Set the request method to post
3. Paste the url below into the request field 
``` https://api.blogspace.com/posts```

4. Go to the Body tab - select Raw- choose JSON
5. Add your blog post data in the following format
``` 
{
    "id":45,
    "title": "The fall of the land"
    "body": "lorem ipsum dolor sit amet, consecteur, adpiscing elit...."
    "userId": 1"
    "CreateDate":"20-10-2025"
}
 ```

6. Click Send to submit your post