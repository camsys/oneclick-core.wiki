# 1ClickCore API Documentation

## Response Formatting
OneClickCore uses the [[JSend Specification|https://labs.omniti.com/labs/jsend]] for for all API v2 JSON responses, and for error responses in API v1.

**examples**
```
{
    "status" : "success",
    "data" : {
        "post" : { "id" : 1, "title" : "A blog post", "body" : "Some useful content" }
     }
}
{
    "status" : "fail",
    "data" : { "title" : "A title is required" }
}
{
    "status" : "error",
    "message" : "Unable to communicate with database"
}
```


## [[API V1]]

## [[API V2]]

## [ReferNET API](https://github.com/camsys/oneclick_refernet/wiki/API)