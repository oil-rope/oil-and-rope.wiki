# Oil & Rope Server API

The tables below show the current RESTful web service architecture implemented in Oil & Rope Project. The listed URL's use the HTTP verbs to return representations of the desired resource.

## Table of contents

- Architecture
  - [Chat](##chat)

## User

| HTTP Verb |      URL      |  Action  |
|-----------|:-------------:|---------:|
| `GET` | /api/regisration/user/ | Returns a list of users **(Admin only)**. |
| `GET` | /api/regisration/user/&lt;id&gt; | Returns given user **(Admin only or logged user)**. |
| `GET` | /api/regisration/profile/ | Returns a list of profiles **(Admin only)**. |
| `GET` | /api/regisration/profile/&lt;id&gt; | Returns a given profule **(Admin only or logged user)**. |