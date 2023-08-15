# Documentation for Maximo REST API
- [All API calls](https://prod.manage.prod.iko.max-it-eam.com/maximo/oas3/api.html#/)
> Make sure you're logged into maximo before you click on the above link, or else it wont work.
### PDFs
* [Link to all of the documents](https://community.ibm.com/community/user/asset-facilities/viewdocument/maximos-rest-api-aka-json-api-os?CommunityKey=ed77c224-45e2-47b0-b574-cc31496f9a41&tab=librarydocuments&LibraryFolderKey=6daea7e7-5628-48a6-9791-c272c1e15bae&DefaultView=folder)
* [Maximo_NextGen_REST_API_-_nextgen.pdf](https://github.com/jonathanmajh/iko_mro_items/files/12347093/Maximo_NextGen_REST_API_-_nextgen.pdf)
    - _This is probably the one you'll use most_
* [Maximo JSON API Reference.pdf](https://github.com/jonathanmajh/iko_mro_items/files/12347088/Maximo.JSON.API.Reference.pdf)
* [Maximo JSON API Overview.pdf](https://github.com/jonathanmajh/iko_mro_items/files/12347089/Maximo.JSON.API.Overview.pdf)
* [Maximo_REST_API_Guide.pdf](https://github.com/jonathanmajh/iko_mro_items/files/12347090/Maximo_REST_API_Guide.pdf)
* [Maximo JSON API - Compare.pdf](https://github.com/jonathanmajh/iko_mro_items/files/12347091/Maximo.JSON.API.-.Compare.pdf)
* [Maximo JSON API_Query.pdf](https://github.com/jonathanmajh/iko_mro_items/files/12347092/Maximo.JSON.API_Query.pdf)

# What is a REST API?
In simple terms, a REST (or RESTful) API allows you to query and send information to a server. In our case, we are communicating with the IKO Maximo database to do things like uploading items, uploading images, retrieving existing items, etc. 

"REST" is simply a [design philosophy](https://www.redhat.com/en/topics/api/what-is-a-rest-api) for the API, so don't worry about it too much.

To communicate with Maximo, you will need to utilize **_HTTP Requests_**. Reading up on http requests is recommended, as this guide will only explain parts that are relevant to Maximo.

Think about requests as a way to "talk" to the server. Each "request" you send to Maximo has 4 key components:

1. **Request Method**
The request method is a way of telling Maximo what type of request you're sending.


## OK, but how do I use the API in my code?
