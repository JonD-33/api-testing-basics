# API Testing Basics with Postman

A beginner API testing project. I built a Postman collection that exercises the four core HTTP methods (GET, POST, PUT, DELETE) against the free [JSONPlaceholder](https://jsonplaceholder.typicode.com/) REST API, and documented what each request should return.

## Requests in the collection

The collection is in `collections/jsonplaceholder-api-tests.json`. Base URL: `https://jsonplaceholder.typicode.com`

| # | Request | Method | Endpoint | Expected result |
| --- | --- | --- | --- | --- |
| 1 | Get all posts | GET | `/posts` | `200 OK` with a JSON array of posts |
| 2 | Get one post | GET | `/posts/1` | `200 OK` with a single post object |
| 3 | Create a post | POST | `/posts` | `201 Created` with the new post in the response |
| 4 | Update a post | PUT | `/posts/1` | `200 OK` with the updated post |
| 5 | Delete a post | DELETE | `/posts/1` | `200 OK` |

JSONPlaceholder is a fake API: it answers write requests as if they worked but doesn't actually save anything, which makes it safe to practice on.

### Request bodies

POST `/posts`:

```json
{
  "title": "My API test post",
  "body": "This is a practice POST request.",
  "userId": 1
}
```

PUT `/posts/1`:

```json
{
  "id": 1,
  "title": "Updated API test post",
  "body": "This post was updated using a PUT request.",
  "userId": 1
}
```

## How I tested

I sent each request in Postman and checked the status code and response body against the expected result above. The screenshots below show each response. The checks were done by reading the responses; the collection doesn't contain automated Postman test scripts yet.

## Running it yourself

1. Install [Postman](https://www.postman.com/downloads/) (the free version is enough).
2. Clone this repo, or download `collections/jsonplaceholder-api-tests.json`.
3. In Postman, choose **Import** and select the JSON file.
4. Open the **JSONPlaceholder API Tests** collection and send each request.

## Screenshots

### Collection overview
![Collection overview](screenshots/1%20collection-overview.png)

### GET all posts
![GET all posts](screenshots/2%20get-all-posts.png)

### GET one post
![GET one post](screenshots/3%20get-single-post.png)

### POST create a post
![POST create a post](screenshots/4%20post-create-post.png)

### PUT update a post
![PUT update a post](screenshots/5%20put-update-post.png)

### DELETE a post
![DELETE a post](screenshots/6%20delete-post.png)

## Project structure

```
.
├── collections/
│   └── jsonplaceholder-api-tests.json   # exported Postman collection (v2.1)
├── screenshots/                         # one screenshot per request
└── README.md
```

## What this project demonstrates

- Building and organizing requests in a Postman collection
- Using GET, POST, PUT and DELETE for create, read, update and delete operations
- Sending JSON request bodies
- Checking status codes and response bodies against expected results
- Documenting test cases so someone else can repeat them

## Author

[JonD-33](https://github.com/JonD-33)
