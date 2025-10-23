## BlogSpace API overview
Blogspace is an api that allows you to create and manage your blog posts without needing to own a website or domain.
## Endpoint -URL
``` https://api.blogspace.com/posts```

## HTTP method 
POST
### Using postman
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
 
## HTTP method
GET
### Using postman
To fetch your posts from the server
1. Open postman
2. Set method to get
3. Paste this url 
``` https://api.blogspace.com/posts/(your post ID) ```
4. Hit send 
You will receive a JSON response showing you the post with the post Id you inputed.

## HTTP method
PATCH
### using postman
To edit or update your post 
1. open postman 
2. set method to PATCH
3. paste this url 
``` https://api.blogspace.com/posts/(your post Id)```
4. Go to the Body tab - select Raw - choose JSON
5. paste something like this sample
``` {
    "title":"The fall of the land(edited)"
    "body": "updated content for the post goes here"
} 
```
You can include any fields you want to update. For example just the body, title or both.
Only the field you edited will be changed everything else stays the same.

6. click send 
You will get a response shoing the updated post.

- Tip

use PATCH only when you want to update part of your document , if you want to edit everything use PUT.

## HTTP method
GET
### Using postman
To fetch a post
1. Go to postman
2. Set your method to GET
3. Paste this URL
``` https://.api.blogspace.com/posts/(your post id) ```
4. Click send
5. The response should  be 200 OK with  the post with the id number you have asked for.

- Tip: If you remove the Id and just input this ``` https://.api.blogspace.com/posts``` you will get all posts not just one.

## HTTP method
DELETE
### Using postman 
To delete your post
1. Go to postman
2. set your method to DELETE
3.Paste this url
``` https://api.blogspace.com/posts/(your post Id)```
4. Hit send 
 Expected response 
 ``` {} ```

 - Note : once a post has been deleted , it is permanently removed and cannot be retrieved.
 In real world API you will need authentication like (ai key or token ) before you can delete a resources.