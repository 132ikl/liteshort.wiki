In order to create a new short URL, simply make a POST request with the form data `long` set to your long link and, optionally, set `short` to your short link.

Everything other than creation of links requires BasicAuth using the username and password defined in the configuration file. To use the following commands, set `api` to the command in the form data of your request.
* `list` and `listshort`
    * Lists all links the the database, sorted by short links.
* `listlong`
    * Lists all links in the database, sorted by long links.
* `delete`
    * Deletes a URL. In the form data, set `short` to the short link you want to delete, or set `long` to delete all short links that redirect to the provided long link.

### Example Request
```
curl -u [admin_username]:[admin_password] \
  -H "Accept: application/json" \
  -d "api=delete" \
  -d "short=[short]" \
  [url]
```