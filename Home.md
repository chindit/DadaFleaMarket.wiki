Dada's Flea Market API
===================

First of all, to use the API, you **must** get an API key.  To do that, simply go to your account and click **Mon compte / Demander une clé d'API**.
> **Note:**
> - Your key is valid for 6 month.  Past this time, you must re-generate a new key.
> - **ANY** API call **MUST** include a **key** parameter with your key value.  Remember to add the **key** parameter to **all** your requests to our API.



----------


Basic API structure.
-------------

Base URL for API is *youdomain/api*.
Following your request, you will add (or not), a subpath to this URL.
Existing subpath are listed here:

 - */town* : Search all Adverts for a town
 - */category* : Search all Adverts for a precise category
 - */town/category* : Search all Adverts in a precise town AND a precise category
 - */add* : Add a new Advert
 - */modify* : Modify an existing Advert
 - */delete* : Delete part of an Advert or all Advert

These elements will be detailed in the following lines.

> **NOTE**
> 
> You can use */global* instead of */town*, */category* or */town/category*.  Use the same parameters as used in subpath.
> Example: 
> ```
> yourdomain/api/global?category=Cars&town=Washington&key=YOUR_API_KEY
> ```

----------

Standard API response.
-------------

A response from the API will always be structured like this:
 - `status` : HTTP Status code response.  Anything other than 200 is not very good for you.
 - `msg` : A detailed error message.
 - `data` : if there is no error (`status` = 200), the `data` part will contain an array of Adverts (except when you request suppression of an Advert).
 
 An Advert is structured like this:
  - `id` : ID 
  - `title` : title
  - `description` : description (pretty explicit, isn't it?)
  - `price` : price
  - `views` : number of views for this Advert
  - `created` : DateTime array.  Contains `date`, `timezone_type` and `timezone`
  - `public` : boolean -> indicates if the Advert is public or not
  - `images` : array.  Contains a list of Images names.
  - `categories` : array.  Contains a list of Categories.  Each category possess an `id` and a `name`
  - `towns` : array.  Contains a list of Towns names.

----------

Querying and Searching
----------

####Searching for a town
To get all Adverts for a town, you must call subpath */town* by *GET* and add a *town* parameter with the name of town you're looking for.
**ATTENTION** : do not forget to use `urlencode()` for the city.
A query should look like this:
```
yourdomain/api/town?town=Bruxelles&key=you_api_key
```
> **NOTE** 
>
> If the number of Adverts exceed 10, only the 10 first results will be returned.  To get next Adverts, just add the parameter *page=X* to your query.  To help you, each response from the API will indicate you how many Adverts were found and how many pages are available.  These elements are located in `$response['data']['nbResults']` and `$response['data']['nbPages']` .

####Searching for a category
Searching for a category is mostly the same method as for the town.  Just change the path to */category* and use the *category* parameter to select your category.
The *category* variable can be either numeric or string.  You can send the ID of the Category you're looking for or it's name.  But remember, if you're using the name, always use `urlencode()` function.

Results will also be paginated, as for the town.  Please reade the note above regardings to this particular point.

####Searching for both town and category
DadaFleaMarket's API allows you to get all Adverts located in a very precise Town and belongings to a precise Category.
To do so, call */town/category* and use a conjunction of both *town* and *category* parameters.
A query should look like this:
```
yourdomain/api/town/category?town=Bruxelles&category=1&key=YOUR_API_KEY
```
As usual, results will be paginated.

Retrieving an Advert
----------
Retrieving an Advert is pretty simple.  Just call basic path and add `ad` parameter.  This parameter can be either Int or String, depending if you send the ID of the Advert or it's Slug.

Creating a new Advert
----------

To create a new Advert, you **must** use the *POST* method and calls */add* path.
Following parameters are **mandatory** 

 - `title` : String, length between 10 and 255 chars.
 - `description` : String, length of minimum 10 chars.
 - `price` : Integer, cannot be lower than 0.
 - `key` : String, your API key
 - `town` : String|array : can be a simple town name (string) or a *numeric* array of different towns.  (Ex: `town[0]`, `town[1]`,…)
 - `category` : String|int|array : can be a simple category identifier (it's ID or Name) or be a *numeric* array of Category identifier

Optional parameters:
 - `image` : this parameter is a bit special.  In fact, you can add up to 3 pictures to your advert, no matter their name.  They can be called `image`, `picture` or even `iLovePHP`, your pictures will be processed normally.
 
 You will receive your newly generated Advert as return value.

Modify an Advert
----------

Modifying an Advert is really easy.  Just call */modify* by *POST* and add these parameters:
**Mandatory parameters**:
 - `key` : String : your API key
 - `ad` : Int|String : Advert identifier.  Can either be it's ID (int) or Slug (as shown in the URL bar in your browser).
> **NOTE**
> Do not try to edit someone else's Advert, you will have trouble ;)

You can add a lot of arguments to your query to modify existing Advert.  Arguments are the same as for creating an Advert (see above for a list).  Every value given will overwrite curent data, except for *town*, *category* and *image*.  For these particular elements, given data will be **added** to existing one.  If you want to remove an element, please continue reading this wonderful documentation, explanation are a bit below. ;)
> **NOTE**
> 
> Limit of 3 pictures is still active, even when modifying an Advert.  If you try to add 2 images to and Advert which already contains 2 or 3 pictures, you will receive an error.

Deleting elements
----------

All delete queries are made by *POST* on */delete* subpath.
As for modification, you **must** send `key` and `ad` parameters and you will only be allowed to delete elements if you are the owner of the Advert.

If you send **no elements**, it will be considered as an Advert suppression request and the whole Advert will be immediatly deleted from our database.

If you want to delete just some elemets, you can use one or more of the following parameters:
 - `category` : Int|String|Array : category identifier.  Can be it's ID, it's name or an array containing a list of ID/Name identifier.  Sending a non existent category identifier will trigger an error.  However, requesting suppression of a Category which no belongs to your Advert will **not** trigger any error.
 - `town` : String|Array : name of a City or array of names.  Same as for Category : requesting suppression of a non-existant town will not trigger any error.
 - `image` : String|Array : name of a picture or array of names.  You can get the names of Advert's images by simply requesting this Advert to the API.  Same as previous, wrong name will not trigger any error.
 
Creating/modifying a Category
----------

> *WARNING* : This functionnality is *reserved to admins*.  You *must* have _ROLE_ADMIN_ to use this part of the API.

To create/modify/delete a Category, call subpath _/api/admin/category_ by *POST*
You must send your key via «key» parameter.

If you want to _create_ a new Category, just send _title_ and _description_ parameters and your category will be created.

> *NOTE* Title of Categories must be unique.  You will receive an error if a Category with the same name already exists.

If you want to _modify_ a Category, send a _category_ parameter with the *ID* (not title) of the Category you want to edit.  You may also submit a _title_ and/or _description_ parameter with the new value you want to set.

If you want to _delete_ a Category, just send the _category_ parameter with the *ID* of the Category.

> *WARNING* : Deleting a Category will delete *ALL* Adverts belonging to this category without asking confirmation.  Think twice before doing that!

Well… that's all folks.  Thanks for reading this doc :)
