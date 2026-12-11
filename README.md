# Postman API Testing

API test collections I built in Postman for two public REST APIs:

1. **restful-api.dev**: create, read, update, partially update and delete an object, plus user register and login.
2. **Trello REST API**: create, read, update, archive and delete a board, a list and a card, checking each step with a follow up GET.

Both collections are exported in Postman Collection v2.1 format and can be imported into Postman and run with the Collection Runner.

## Folder structure

```
postman-api-testing/
  collections/
    restful-api-dev-crud.postman_collection.json
    trello-api-tests.postman_collection.json
  environments/
    trello-api.postman_environment.example.json
  screenshots/
    restful-api-run.png
    trello-run.png
```

## Run results

Both collections run in the Postman Collection Runner with all tests passing.

**restful-api.dev CRUD Tests:** 44 tests, 0 errors

![restful-api.dev run results](screenshots/restful-api-run.png)

**Trello API Tests:** 53 tests, 0 errors

![Trello run results](screenshots/trello-run.png)

## 1. restful-api.dev CRUD Tests

Base URL: `https://api.restful-api.dev`

| Request | Method | Main checks |
|---|---|---|
| Get All Collections | GET | Status and response time |
| Get Objects | GET | Status and response time |
| Create Object | POST | id exists, name is correct; saves the id in `ObjectID` |
| Get Single Object | GET | the returned id matches `ObjectID`, name is correct |
| Update Object | PUT | name and year are updated |
| Partially Update Object | PATCH | name is updated |
| Get Updated Object | GET | PATCH name is saved and the year from PUT is not changed |
| Delete Object | DELETE | response includes "has been deleted" |
| Get Deleted Object | GET | returns 404 |
| Register New User | POST | token, token type Bearer, expiry 3600 seconds, user id, email and name are correct |
| Authenticate User | POST | same token checks, logged in with the registered email, same user id as register |

**Collection level tests (run after every request):**

* Status code is 200, for every request except Get Deleted Object, where 404 is expected
* Response time is less than 2000 ms

**Request chaining:**

* Create Object saves the new id with `pm.collectionVariables.set("ObjectID", jsonData.id)`, and the GET, PUT, PATCH and DELETE requests use `{{ObjectID}}` in the URL.
* A pre-request script on Register New User makes a new email every run with `"testuser" + Date.now() + "@example.com"`, so the collection can be run again without a "user already exists" error.
* Register New User saves the user id in `userID`, and Authenticate User logs in with the same `{{userEmail}}` and checks it gets the same user back.

**PUT vs PATCH:** Get Updated Object checks that PATCH changed only the name and kept the year that PUT set.

**Authentication:** the collection uses API Key auth (`x-api-key` header) with the value `{{api_key}}`. The users created by register and login are dummy test accounts.

## 2. Trello API Tests

Base URL: `https://api.trello.com` (set in the environment as `baseUrl`)

The requests run in order and each one uses the ids saved by the requests before it.

| Step | Requests | Main checks |
|---|---|---|
| Board | Create Board, Get Created Board | id, name and url exist, name matches the random name, board is not closed |
| List | Create List, Get Created List | list name is correct, list belongs to the board |
| Card | Create Card, Get Created Card | card name is correct, card belongs to the list |
| Update | Update Board, List, Card, and a GET after each | new name is returned and the GET shows it was saved |
| Delete card | Delete Card, Get Deleted Card | delete returns 200, GET returns 404 |
| Archive list | Archive List, Get Archived List | `closed` is true in both |
| Delete board | Delete Board, Get Deleted Board | delete returns 200 with `_value` null, GET returns 404 with "The requested resource was not found." |

**Collection level test:** response time is less than 1000 ms for every request.

**What the scripts use:**

* **Pre-request scripts** create random names, for example `"Myboard" + randomNumber`, so each run makes a new board, list and card.
* **Test scripts** save ids with `pm.environment.set("boardID", jsonData.id)` and the same for `listID` and `cardID`.
* **Assertions** with `pm.test` and `pm.expect`: status codes (200 and 404), field values with `to.eql`, fields that must exist with `to.exist`, and response text with `to.include`.
* **Environment variables** for the base URL, the API key, the token and the saved ids.

## How to run

### restful-api.dev

1. Get a free API key from https://restful-api.dev.
2. In Postman, click **Import** and select `collections/restful-api-dev-crud.postman_collection.json`.
3. Open the collection, go to the **Variables** tab and put your key in the **Current value** of `api_key`.
4. Run the collection with the **Collection Runner**. Keep the request order, because Create Object and Register New User save values used by the requests after them.

### Trello

1. Log in to Trello and get your API key and token from https://trello.com/power-ups/admin.
2. Import `collections/trello-api-tests.postman_collection.json` and `environments/trello-api.postman_environment.example.json`.
3. Select the **Trello API** environment and put your key and token in the **Current value** of `trello_api_key` and `trello_token`.
4. Run the collection with the **Collection Runner** in the order shown. The last requests delete the board, so nothing is left behind in your Trello account.

## Notes

* No real keys or tokens are stored in this repository. The files only contain the placeholders `YOUR_API_KEY`, `YOUR_TRELLO_API_KEY` and `YOUR_TRELLO_TOKEN`.
* Keep your real values in **Current value** only, so they are not saved when you export or share a collection.
* The response time tests use 2000 ms for restful-api.dev and 1000 ms for Trello. A slow network can make them fail even when the API works.

## Tools

Postman, JavaScript (Postman test scripts), REST APIs, JSON
