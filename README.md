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
```

## 1. restful-api.dev CRUD Tests

Base URL: `https://api.restful-api.dev`

| Request | Method | What it does |
|---|---|---|
| Get All Collections | GET | Lists my collections |
| Get Objects | GET | Lists the objects in `MyCollection1` |
| Create Object | POST | Creates an object and saves its `id` in the `ObjectID` collection variable |
| Get Single Object | GET | Reads the created object by `{{ObjectID}}` |
| Update Object | PUT | Replaces the whole object |
| Partially Update Object | PATCH | Changes only the name |
| Delete Object | DELETE | Deletes the object |
| Register New User | POST | Registers a test user |
| Authenticate User | POST | Logs in with a test user |

**Tests (collection level, run after every request):**

* Status code is 200
* Response time is less than 1000 ms

**Request chaining:** Create Object saves the new id with `pm.collectionVariables.set("ObjectID", jsonData.id)`, and the GET, PUT, PATCH and DELETE requests use `{{ObjectID}}` in the URL.

**Authentication:** the collection uses API Key auth (`x-api-key` header) with the value `{{api_key}}`. The users in the register and login bodies are dummy test accounts.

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
4. Run the collection with the **Collection Runner**. Keep the request order, because Create Object sets the id used by the requests after it.

### Trello

1. Log in to Trello and get your API key and token from https://trello.com/power-ups/admin.
2. Import `collections/trello-api-tests.postman_collection.json` and `environments/trello-api.postman_environment.example.json`.
3. Select the **Trello API** environment and put your key and token in the **Current value** of `trello_api_key` and `trello_token`.
4. Run the collection with the **Collection Runner** in the order shown. The last requests delete the board, so nothing is left behind in your Trello account.

## Notes

* No real keys or tokens are stored in this repository. The files only contain the placeholders `YOUR_API_KEY`, `YOUR_TRELLO_API_KEY` and `YOUR_TRELLO_TOKEN`.
* Keep your real values in **Current value** only, so they are not saved when you export or share a collection.
* The response time test uses 1000 ms. A slow network can make it fail even when the API works.

## Tools

Postman, JavaScript (Postman test scripts), REST APIs, JSON
