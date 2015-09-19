# API

## <a name="general"></a>General

### <a name="invalid_access_token"></a>Sending requests with invalid "access_token"

When access_token is invalid server returns response with status `401`

### <a name="forbidden"></a>Accessing forbidden resources

When trying to access restricted area status `403` will be returned.

``` json
{
    "message": "You are not authorized to access this resource."
}
```

### <a name="not_found"></a>Resource not found

When object in the database cannot be found then status `404` will be returned.

```json
{
    "message": "Not found"
}
```

### <a name="parameter_missing"></a>Parameter Missing

When trying to create / update object but non of the required parameters is given.

Response status is 400 (bad request).

```json
{
    "message": "Parameter Missing"
}
```

### <a name="locales"></a>Locales

You can specify locale for API calls. If you do in the response you will get messages in the language which matches given locale.

To set a locale you need to specify it in the `Accept-Language` header. Application will recognise it automatically. Use values like: **"en", "pl", "de", etc.**

When you send requests which requires access token application will automatically detect proper locale for given user. No need to specify locale in this case.

**Important:** If you specify locale in the header it has higher priority than user's locale.

## <a name="authentication"></a>User authentication

**Important:** For both logging in and registration please add `X-Source` header with value `ios` or `android` depending on the device.

### <a name="sign_in"></a>Sign in

Request `POST` to:

`https://www.creatubbles.com/api/v1/users/sign_in.json`

**Required params:**
- user - hash which includes following data:
  - email
  - password

**Statuses:**
- 200 - ok
- 401 - unauthorised

**Responses:**

Correct (200)
```json
{ 
    "message": "Sign in sucessfull", 
    "access_token" : "NYx3GAUbUToGytShVTAC" 
}
```

Invalid (401)
```json
{ 
    "message" : "Invalid email or password", 
    "access_token" : null 
}
```

**Example:**
``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X POST https://www.creatubbles.com/api/v1/users/sign_in.json -d '{"user" : { "email" : "your_email", "password" : "your_password" }}' 
```

### <a name="sign_up"></a>Sign up

Request `POST` to:

`https://www.creatubbles.com/api/v1/users.json`

**Required params:**

All params should be wrapped in "user" hash. The hash should contain following data:
- email
- password
- country (2 characters country code, i.e.: PL, US, DE)

**Optional params:**
- signed_up_as
  - 1 - Parent
  - 2 - Instructor
  - 3 - Fan
- username

**Notice:** If user type not specified by default "Parent" role will be assigned.

**Statuses:**
- 200 - ok
- 422 - unprocessable entity

**Responses:**

Correct (200)
```json
{
      "id": 33,
      "username": "bob",
      "email": "bobdoe@hotmail.org",
      "created_at": "2014-07-07T19:53:35Z",
      "country": "US",
      "role": "parent",
      "is_teacher": false,
      "newsletter": true,
      "is_loggable": true,
      "is_site_admin": false,
      "access_token": "FPp3rCyczkEFjRsTXyMq"
}
```

**Notice:** You will get `access_token` right away so there is no need to sign in after signing up.

Invalid (422)
```json
{
    "errors": {
        "email": [
            "has already been taken"
        ],
        "password": [
            "is too short (minimum is 6 characters)"
        ],
        "username": [
            "has already been taken"
        ]
    }
}
```

**Example:**
``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X POST https://www.creatubbles.com/api/v1/users.json -d '{"user" : { "email" : "test@test.com", "password" : “pass123" }}'
```

### <a name="sign_in_token"></a>Signing in with user_token and user_email

In some url's in GET request you can specify user_token and user_email as additional parameters and user will be automatically logged in when accessing this URL.

For example:

`https://www.creatubbles.com/user/1?user_token=abc123&user_email=joe@example.com`

## <a name="users"></a>Users

### <a name="users_profile"></a>Get user's profile

Request `GET` to:

`https://www.creatubbles.com/api/v1/users/:id.json`

Where `:id` is an ID of a user. When `:id` is specified as `me` then the current user's profile will be displayed (user who owns the access_token).

**Statuses:**
- 200 - ok
- 401 - unauthorised (access_token is invalid)
- 403 - forbidden (in some cases)
- 404 - not found (user with given ID is not found in the DB)

**Responses:**

Correct (200)
```json
{
      "id": 33,
      "username": "bob",
      "email": "bobdoe@hotmail.org",
      "created_at": "2014-07-07T19:53:35Z",
      "country": "US",
      "role": "parent",
      "is_teacher": false,
      "newsletter": true,
      "is_loggable": true,
      "is_site_admin": false
}
```

**Example:**

Any user:
``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X GET https://www.creatubbles.com/api/v1/users/33.json?access_token=p2BForw4cVqNhqYr2pDy 
```

Me:
``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X GET https://www.creatubbles.com/api/v1/users/me.json?access_token=p2BForw4cVqNhqYr2pDy 
```

### <a name="auth_token"></a>Get user's authentication token

Request `GET` to:

`https://www.creatubbles.com/api/v1/sessions/auth_token.json`

**Required params:**
- access_token - user's access token.

**Statuses:**
- 200 - ok
- 401 - unauthorised (access_token is invalid)

**Responses:**

Correct (200):

``` JSON
{
    "auth_token": "YphKLvKqz7pXChCkHnKU"
}
```

**Example:**

``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X GET https://www.creatubbles.com/api/v1/sessions/auth_token?access_token=FcxPwwgmyUoPQfnfsEvx
```

### <a name="user_token"></a>Get user token

*Deprecation note:* `user_token` has the same value as `auth_token` but we won't user `auth_token` any more. Soon auth_token request will be deprecated.

Request `GET` to:

`https://www.creatubbles.com/api/v1/sessions/user_token.json`

**Required params:**
- access_token - user's access token.

**Statuses:**
- 200 - ok
- 401 - unauthorised (access_token is invalid)

**Responses:**

Correct (200):

``` JSON
{
    "user_token": "YphKLvKqz7pXChCkHnKU"
}
```

**Example:**

``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X GET https://www.creatubbles.com/api/v1/sessions/user_token?access_token=FcxPwwgmyUoPQfnfsEvx
```


## <a name="creators"></a>Creators

### <a name="users_creators"></a>Get user's creators

Request `GET` to:

`https://www.creatubbles.com/api/v1/users/:user_id/creators.json`

Where `:user_id` is an ID of a user. When `:user_id` is specified as `me` then the current user's creators will be listed.

**Statuses:**
- 200 - ok
- 401 - unauthorised (access_token is invalid)
- 403 - forbidden (in some cases)
- 404 - not found (user with given ID is not found in the DB)

**Required params (only if :user_id is specified as 'me'):**
- access_token - user's access token.

**Optional params:**
- page - results from specific page. By default application will return 200 creators per page. If "page" param is not given application will return all creators.

**Responses:**

Correct (200)
```json
{
    "total_entries": 1140,
    "total_pages": 6,
    "page": "1",
    "next": "http://localhost:5000/api/v1/users/123/creators?access_token=af6e35bf83e7bb5a29a97b63edb921edecb6280e28577e4fac55108f161&page=2",
    "prev": null,
    "first": "http://localhost:5000/api/v1/users/123/creators?access_token=af6e35bf83e7bb5a29a97b63edb921edecb6280e28577e4fac55108f161&page=1",
    "last": "http://localhost:5000/api/v1/users/123/creators?access_token=af6e35bf83e7bb5a29a97b63edb921edecb6280e28577e4fac55108f161&page=6",
    "creators": [
        {
            "id": 15,
            "name": "Boby",
            "created_at": "2013-05-30T13:47:41Z",
            "avatar_url": "https://d1xsaj12jh4dpg.cloudfront.net/users/5/creations/19/matrix_view_retina/2013213013creation.jpg",
            "creator_user_id": 913,
            "birth_month": 5,
            "birth_year": 2006,
            "age": "8y 5m",
            "is_male": true,
            "groups": [
                {
                    "id": 62,
                    "name": "Class2013"
                }
            ],
            "country": {
                "code": "JP",
                "name": "Japan"
            },
            "views_count": 168,
            "followers_count": 1,
            "followings_count": 0
        }
    ]
}
```

**Example:**

``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X GET https://www.creatubbles.com/api/v1/users/33/creators.json?access_token=p2BForw4cVqNhqYr2pDy 
```

### <a name="create_users_creator"></a>Create user's Creator

Request `POST` to:

`https://www.creatubbles.com/api/v1/users/me/creators.json`

**Required params:**
- access_token - user's access token
- creator - hash which includes following data:
  - name - unique name
  - birth_year - i.e.: 2005
  - birth_month - integer between 1 and 12
  - country - i.e.: PL, UK, CH, etc.

**Optional params:**
- within creator hash described above:
  - gender - boolean value (1 - male, 0 - female) - if not given -> female

**Statuses:**
- 200 - ok
- 401 - unauthorised
- 406 - not acceptable - validation error appeared

**Responses:**

Correct (200)
```json
{
    "message": "Congratulations! You have added a new Creator: %{name}",
    "creator": {
        "id": 3898,
        "name": "MrWolf",
        "created_at": "2015-02-04T12:19:20Z",
        "avatar_url": "http://creatubbles.local/assets/default_avatars/1.jpg",
        "creator_user_id": 4524,
        "birth_month": 12,
        "birth_year": 2003,
        "age": "11y 2m",
        "is_male": true,
        "groups": [],
        "country": {
            "code": "CH",
            "name": "Switzerland"
        },
        "views_count": 0,
        "followers_count": 0,
        "followings_count": 0
    }
}
```

Invalid (401) - empty response

Invalid (406)
```json
{
    "message": "Creator couldn't be saved",
    "creator": {
        "errors": {
            "gender": [
                "can't be blank"
            ],
            "name": [
                "has already been taken, but 'adsds331asd2' is available."
            ],
            "birth_year": [],
            "base": [
                "Please confirm the age of your Creator."
            ]
        }
    }
}
```

**Example:**
``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X POST https://www.creatubbles.com/api/v1/users/me/creators.json?access_token=1234ABCD -d '{"creator" : { "name" : "MrWolf", "birth_year" : "2005", "birth_month" : "12", "country" : "CH", "gender" : 1 }}' 
```

### <a name="creators_followings"></a>Get creator's following users

Request `GET` to:

`https://www.creatubbles.com/api/v1/creators/:creator_id/users/following.json`

Where `:creator_id` is an ID of a Creator.

**Optional params:**
- page - by default 1. You can choose what page you want to get. Per page there will be 10 results.

**Statuses:**
- 200 - ok
- 404 - not found (user with given ID is not found in the DB)

**Responses:**

Correct (200)
```json
{
    "total_entries": 1,
    "total_pages": 1,
    "page": 1,
    "users": [
        {
            "id": 909,
            "username": "Arrr2009",
            "email": "arrr2009@creators.creatubbles.com",
            "created_at": "2014-09-29T09:14:03Z",
            "country": "US",
            "display_name": "Arrr2009",
            "bubble_count": 118,
            "is_teacher": false,
            "newsletter": false,
            "is_loggable": true,
            "is_site_admin": false
        }
    ]
}
```

**Examples:**

``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X GET https://www.creatubbles.com/api/v1/creators/33122/users/following.json
```

``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X GET https://www.creatubbles.com/api/v1/creators/33122/users/following.json?page=2
```

### <a name="creators_followers"></a>Get creator's followers

Request `GET` to:

`https://www.creatubbles.com/api/v1/creators/:creator_id/users/followers.json`

Where `:creator_id` is an ID of a Creator.

**Optional params:**
- page - by default 1. You can choose what page you want to get. Per page there will be 10 results.

**Statuses:**
- 200 - ok
- 404 - not found (user with given ID is not found in the DB)

**Responses:**

Correct (200)
```json
{
    "total_entries": 1,
    "total_pages": 1,
    "page": 1,
    "users": [
        {
            "id": 909,
            "username": "Arrr2009",
            "email": "arrr2009@creators.creatubbles.com",
            "created_at": "2014-09-29T09:14:03Z",
            "country": "US",
            "display_name": "Arrr2009",
            "bubble_count": 118,
            "is_teacher": false,
            "newsletter": false,
            "is_loggable": true,
            "is_site_admin": false
        }
    ]
}
```

**Examples:**

``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X GET https://www.creatubbles.com/api/v1/creators/33122/users/followers.json
```

``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X GET https://www.creatubbles.com/api/v1/creators/33122/users/followers.json?page=2
```


## <a name="galleries"></a>Galleries

### <a name="users_galleries"></a>Get user's galleries

Request `GET` to:

`https://www.creatubbles.com/api/v1/users/:user_id/galleries.json`

Where `:user_id` is an ID of a user. When `:user_id` is specified as `me` then the current user's galleries will be listed.

**Statuses:**
- 200 - ok
- 401 - unauthorised (access_token is invalid)
- 403 - forbidden (in some cases)
- 404 - not found (user with given ID is not found in the DB)

**Responses:**

Correct (200)
```json
{
    "total": 1,
    "galleries": [
        {
            "id": 104,
            "name": "peter's Gallery",
            "description": "Test by Peter",
            "gallery_type": "user",
            "created_at": "2014-09-04T14:51:29Z",
            "banner": "/assets/defaults/header_retina_gallery.jpg",
            "is_open_for_all": true,
            "owner_id": 3,
            "owner_type": "User"
        }
    ]
}
```

**Example:**

``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X GET https://www.creatubbles.com/api/v1/users/me/galleries.json?access_token=7XU7er3Ukr76KBxZUKH
```

### <a name="create_users_gallery"></a>Create user's gallery

Request `POST` to:

`https://www.creatubbles.com/api/v1/users/me/galleries.json`

**Required params:**
- access_token - user's access token
- gallery - hash which includes following data:
  - name

**Optionsl params:**
- within gallery hash described above:
  - description
  - open_for_all - a boolean value (1 or 0). If enabled a gallery will be open for everyone.

**Statuses:**
- 200 - ok
- 401 - unauthorised
- 406 - not acceptable - validation error appeared

**Responses:**

Correct (200)
```json
{
    "message": "Your gallery has been successfully created",
    "gallery": {
        "id": 196,
        "name": "My gallery",
        "description": "My description",
        "gallery_type": "user",
        "created_at": "2015-02-04T11:24:45Z",
        "banner": "http://creatubbles.local/assets/defaults/header_retina_gallery.jpg",
        "is_open_for_all": true,
        "owner_id": 779,
        "owner_type": "User"
    }
}
```

Invalid (401) - empty response

Invalid (406)
```json
{
    "message": "Gallery couldn't be saved",
    "gallery": {
        "errors": {
            "name": [
                "can't be blank"
            ]
        }
    }
}
```

**Example:**
``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X POST https://www.creatubbles.com/api/v1/users/me/galleries.json?access_token=1234ABCD -d '{"gallery" : { "name" : "My gallery" }}' 
```




## <a name="creations"></a>Creations

### <a name="get_creations"></a>Get creations

Request `GET` to:

`https://www.creatubbles.com/api/v1/creations.json`

or

`https://www.creatubbles.com/api/v1/creators/:creator_id/creations.json`

**Optionsl params:**
- creator_id - an ID of a creator whos creations we want to get. In case when there will be given an :creator_id which does not exists in the database system will return empty array of results.
- by_creator - you don't have to specify :creator_id as shown above. You can use first request and add parameter "by_creator" with ID of a creator. Result will be the same.
- access_token - when given also private creations will be visible (just the one which belong to the authorized user)
- featured - a boolean parameter. Scope to return "staff picks"
- recent - a boolean parameter. Scope to return most recent creations
- popular - a boolean parameter. Scope to return the most popular creations
- bubbled - a boolean parameter. IMPORTANR: Must be given together with "by_creator" scope or :creator_id parameter. Returns creations bubbled by given Creator.
- page - by default 1. You can choose what page you want to get. Per page there will be 10 results.

**Statuses:**
- 200 - ok

**Responses:**

Correct (200)
```json
{
    "total_entries": 1,
    "total_pages": 1,
    "page": 1,
    "creations": [
        {
            "id": 4663,
            "user_id": 1,
            "name": "111111A clay bowl121122ss",
            "created_at": "2014-10-04T11:07:59Z",
            "created_at_month": 1,
            "created_at_year": 2014,
            "comments_count": 3,
            "bubble_count": 12,
            "views_count": 34,
            "last_bubbled_at": "2015-01-23T05:53:25Z",
            "last_commented_at": "2014-10-10T13:54:51Z",
            "last_submitted_at": null,
            "image": {
                "url": "https://d3fll5fltyv3n9.cloudfront.net/users/1/creations/4663/original/1418653679creation.jpg",
                "full_view": {
                    "url": "https://d3fll5fltyv3n9.cloudfront.net/users/1/creations/4663/full_view/1418653679creation.jpg"
                },
                "list_view_retina": {
                    "url": "https://d3fll5fltyv3n9.cloudfront.net/users/1/creations/4663/list_view_retina/1418653679creation.jpg"
                },
                "list_view": {
                    "url": "https://d3fll5fltyv3n9.cloudfront.net/users/1/creations/4663/list_view/1418653679creation.jpg"
                },
                "matrix_view_retina": {
                    "url": "https://d3fll5fltyv3n9.cloudfront.net/users/1/creations/4663/matrix_view_retina/1418653679creation.jpg"
                },
                "matrix_view": {
                    "url": "https://d3fll5fltyv3n9.cloudfront.net/users/1/creations/4663/matrix_view/1418653679creation.jpg"
                },
                "gallery_mobile": {
                    "url": "https://d3fll5fltyv3n9.cloudfront.net/users/1/creations/4663/gallery_mobile/1418653679creation.jpg"
                },
                "explore_mobile": {
                    "url": "https://d3fll5fltyv3n9.cloudfront.net/users/1/creations/4663/explore_mobile/1418653679creation.jpg"
                },
                "share": {
                    "url": "https://d3fll5fltyv3n9.cloudfront.net/users/1/creations/4663/share/1418653679creation.jpg"
                }
            },
            "creators": [
                {
                    "id": 33122,
                    "name": "Albert",
                    "age": "4y 7m"
                }
            ],
            "store_dir": "users/1/creations/4663"
        }
    ]
}
```

**Examples:**

``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X GET https://www.creatubbles.com/api/v1/creators/33122/creations.json?access_token=abcd1234
```

``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X GET https://www.creatubbles.com/api/v1/creators/33122/creations.json?bubbled=true
```

``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X GET https://www.creatubbles.com/api/v1/creations.json?featured=true&page=2
```


### <a name="creation_upload"></a>Upload (new creation)

**The process**

1) Create `Creation` object without an image.

Request `POST` to:

`https://www.creatubbles.com/api/v1/creations.json`

**Required params:**
Nothing, all optional.

**Optional params:**
- creation - hash which includes following data:
  - name (string)
  - creator_ids (string, i.e.: "831, 332" or just a single string number like "123")
  - created_at_month (integer, i.e.: 12)
  - created_at_year (integer, i.e.: 2014)
  - url (link to uploaded image)
  - callback_url (when the creation image will finish processing application will send the information to this url)
  - gallery_id - when present creates a submission for given creation and gallery
  - reflection (user's "reflection" / "comment" about the creation)
    - text
    - video_url (has to be a valid URL)
  - source - overwrites default 'source' which depends on the device. Can be any string up to 25 characters.

**Statuses:**
- 200 - ok
- 401 - unauthorised (access_token is invalid)
- 422 - unprocessable entity (validation errors)

**Responses:**

Correct (200)

``` JSON
{
    "creation": {
        "id": 1234,
        "user_id": 1,
        "name": "Rainbow",
        "created_at": "2015-04-14T13:29:32Z",
        "created_at_month": 4,
        "created_at_year": 2015,
        "reflection": {
            "created_at": "2015-04-14T13:29:32Z",
            "creation_id": 6364,
            "id": 3,
            "text": "My comment",
            "text_approved": -1,
            "updated_at": "2015-04-14T13:29:32Z",
            "video_approved": -1,
            "video_identifier": "abcdef12345",
            "video_service": "youtube"
        },
        "comments_count": 0,
        "bubble_count": 0,
        "views_count": 0,
        "last_bubbled_at": null,
        "last_commented_at": null,
        "last_submitted_at": null,
        "image": null,
        "creators": [
            {
                "id": 3311,
                "name": "asia",
                "age": "4y 9m"
            }
        ],
        "store_dir": "users/1/creations/121212"
    }
}
```

Invalid (422)

``` JSON
{
    "errors": {
        "created_at_year": ["can't be blank"],
        "created_at_month": ["can't be blank"],
        "creator_ids": [ "can't be blank" ]
    }
}
```

2) Together with the response web server will send the proper path where to send image on S3 server ('store_dir' column).

**IMPORTANT:**
Mobile app has to upload image to S3 server by its own. Uploaded filename should look like `1400769931creation.jpg`. Notice **timestamp** at the beginning of the filename and **jpg** extension. 

When upload is completed it should send a PUT request back to the web server with ID of creation and filename of uploaded file.

Request 'PUT' to:

`https://www.creatubbles.com/api/v1/creations/:id.json`

Where `:id` is an ID of a creation we want to update.

**Statuses:**
- 204 - ok
- 401 - unauthorised (access_token is invalid)
- 403 - forbidden (when trying to access resource which does not belong to the user)
- 422 - unprocessable entity (validation errors)

**Parameters (all optional):**
- creation - hash which includes following data:
  - name (string)
  - creator_ids (string, i.e.: "831, 332" or just a single string number like "123")
  - created_at_month (integer, i.e.: 12)
  - created_at_year (integer, i.e.: 2014)
  - url (link to uploaded image)
  - callback_url (when the creation image will finish processing application will send the information to this url)
  - gallery_id - when present creates a submission for given creation and gallery
  - reflection (user's "reflection" / "comment" about the creation)
    - text
    - video_url (has to be a valid URL)

**Notice:** You can update image many times. Whenever you send "url" param in the "creation" hash the image will be updated and processed.

Callback request is a `POST` request. It sends also the ID of a creation that has successfully been processed.

``` JSON
{
    "id": 123
}
```

3) Once image processing is finished the status of the image will be changed automatically and creation will become visible to users.

## <a name="search"></a>Search

### <a name="search_creations"></a>Search for creations

Request `GET` to:

`https://www.creatubbles.com/api/v1/search/creations.json`

**Required params:**
- search - a string (search phrase), i.e.: 'rainbow'

**Optional params:**
- page - by default 1. You can choose what page you want to get. Per page there will be 10 results.

**Statuses:**
- 200 - ok

**Responses:**

Correct (200)
```json
{
    "total_entries": 21,
    "total_pages": 3,
    "page": "3",
    "creations": [
        {
            "id": 1628,
            "user_id": 19,
            "name": "虹",
            "created_at": "2013-05-30T16:23:16Z",
            "created_at_month": 5,
            "created_at_year": 2010,
            "comments_count": 0,
            "bubble_count": 1,
            "views_count": 5,
            "last_bubbled_at": "2014-05-23T06:03:39Z",
            "last_commented_at": null,
            "last_submitted_at": null,
            "image": {
                "url": "https://d3fll5fltyv3n9.cloudfront.net/users/9/creations/168/original/1418676987creation.jpg",
                "full_view": {
                    "url": "https://d3fll5fltyv3n9.cloudfront.net/users/9/creations/168/full_view/1418676987creation.jpg"
                },
                "list_view_retina": {
                    "url": "https://d3fll5fltyv3n9.cloudfront.net/users/9/creations/168/list_view_retina/1418676987creation.jpg"
                },
                "list_view": {
                    "url": "https://d3fll5fltyv3n9.cloudfront.net/users/9/creations/168/list_view/1418676987creation.jpg"
                },
                "matrix_view_retina": {
                    "url": "https://d3fll5fltyv3n9.cloudfront.net/users/9/creations/168/matrix_view_retina/1418676987creation.jpg"
                },
                "matrix_view": {
                    "url": "https://d3fll5fltyv3n9.cloudfront.net/users/9/creations/168/matrix_view/1418676987creation.jpg"
                },
                "gallery_mobile": {
                    "url": "https://d3fll5fltyv3n9.cloudfront.net/users/9/creations/168/gallery_mobile/1418676987creation.jpg"
                },
                "explore_mobile": {
                    "url": "https://d3fll5fltyv3n9.cloudfront.net/users/9/creations/168/explore_mobile/1418676987creation.jpg"
                },
                "share": {
                    "url": "https://d3fll5fltyv3n9.cloudfront.net/users/9/creations/168/share/1418676987creation.jpg"
                }
            },
            "creators": [
                {
                    "id": 132,
                    "name": "BOB",
                    "age": "8y 3m"
                }
            ],
            "store_dir": "users/92/creations/1618"
        }
    ]
}
```

**Example:**

``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X GET https://www.creatubbles.com/api/v1/search/creations.json?search=rainbow&page=3
```

## <a name="amazon"></a>Amazon

### <a name="amazon_token"></a>Get AWS temporary token

Request `GET` to:

`https://www.creatubbles.com/api/v1/sessions/aws_token.json`

**Required params:**
- access_token - user's access token.

**Statuses:**
- 200 - ok
- 401 - unauthorised (access_token is invalid)
- 406 - not_acceptable (AWS WebServices error - sometimes caused by invalid amazon credentials)
- 500 - internal_server_error (something went wrong - either on AWS or server side)

**Responses:**

Correct (200):

``` JSON
{
    "credentials": {
        "session_token": "AQoDYXdzEB8a4AF+raiKWZXVUUJWBTQe5uSky8Se6Gd62LJpYw9ZWYaSXNBUReY3Rnj1bsv4YPgJszB6UXtxsf7mSuYakKVX32JuImH3LxJ+ZY2SbkOZsbViRkearJHAQh9jSjgAMmQnFsZTFCL8flqM9lKCTMgzOMMuwxdZq6HZ/12ubH+4e7YxSw0WJM32NmIsm+4olKdRcMMJZT6OyocuVfIo4Oasw7aqNBdNwNnxvZCjk5VBnAtfIX78RwIijD5dVtUiOwmaar3/x9tszwxkrWFJBSzlEY0q6JxPiCEo/qiBQ==",
        "secret_access_key": "arsqy2Sqb2JoDsGwis/Qf9Y0UvhzxZER39L5J1u",
        "access_key_id": "ASIAIWQUSI3MSGDEYBFQ"
    },
    "expires_at": "2014-11-08T22:56:20Z"
}
```

Invalid (406) - wrong / missing credentials (server side error)

``` JSON
{
    "error": "Missing Credentials"
}
```

Invalid (500) - something went wrong (unknown error)

``` JSON
{
    "error": "This is an error message"
}
```

**Example:**

``` bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X GET https://www.creatubbles.com/api/v1/sessions/aws_token.json?access_token=FcxPwwgmyUoPQfnfsEvx
```