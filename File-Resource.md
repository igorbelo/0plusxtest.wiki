### GET `/api/files`


This endpoint will return all the files (images) created.
#### Format
You can specify the format of the return by setting a query parameter `format` like:

GET `/api/files/?format=json`.

If you don't specify any the DRF HTML default interface will be rendered.
#### Filter
To filter out files by its `text` you can set a `search` query parameter like:

GET `/api/files/?search=sunshine`.

### GET `/api/files/<pk>`
This endpoint returns the info of a specific image, where the `<pk>` above means the primary key (ID) of the image.

### POST `/api/files`
You use `POST` when you pretend to create a file resource. In this case an example of request is:

`POST /api/files/` with the following `application/json` body:
```json
{
  "text": "A text for your image",
  "image": "base64image"
}
```
You must pass the `application/json` in the `Content-Type` header.

You can hit this endpoint using multipart form data as well so the image doesn't need to be base64 encoded.

Remember that for `POST` requests you need to be authenticated with `Basic Authentication` as described [here](https://github.com/igorbelo/0plusxtest/wiki/Authentication).

### PUT `/api/files/<pk>`
You use `PUT` when you want to perform changes in an existing resource. The `<pk>` represents the resource that you want to change. An example of request:

`PUT /api/files/5/` with the following `application/json` body:
```json
{
  "text": "My new text for image 5."
}
```
You must pass the `application/json` in the `Content-Type` header.

Remember that for `PUT` requests you need to be authenticated with `Basic Authentication` as described [here](https://github.com/igorbelo/0plusxtest/wiki/Authentication).