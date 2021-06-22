# Oil & Rope Server API

The tables below show the current RESTful web service architecture implemented in Oil & Rope Project. The listed URL's use the HTTP verbs to return representations of the desired resource.

## Table of contents

- Architecture
  - [User](#user)
  - [Chat](#chat)

## User

| HTTP Verb |      URL      |  Action  |
|-----------|:-------------:|---------:|
| `GET` | /api/regisration/user/ | Returns a list of users **(Admin only)**. |
| `GET` | /api/regisration/user/&lt;id&gt; | Returns given user **(Admin only or logged user)**. |
| `GET` | /api/regisration/profile/ | Returns a list of profiles **(Admin only)**. |
| `GET` | /api/regisration/profile/&lt;id&gt; | Returns a given profile **(Admin only or logged user)**. |

## Chat

| HTTP Verb |      URL      |  Action  |
|-----------|:-------------:|---------:|
| `GET` | /api/chat/chat/ | Returns a list of user's chat **(All chats if admin)**. |
| `GET` | /api/chat/chat/&lt;id&gt; | Returns given chat if user's in it **(If admin returns chat even if user not in it)**. |
| `GET` | /api/chat/message/ | Returns a list of user's messages **(All messages if admin)**. |
| `GET` | /api/chat/message/&lt;id&gt; | Returns a given message if user is author **(If admin returns given message anyway)**. |