# Student Map API (Supabase)

Backend for the MEC student map. No custom server: the frontend talks directly to Supabase's auto-generated REST API using plain `fetch`.

## Setup (replace the two placeholders)

```javascript
const SUPABASE\_URL = "https://zgzcudzatsmygibnfnxt.supabase.co";   // e.g. https://abcdefgh.supabase.co  (no trailing slash, no /rest/v1)
const SUPABASE\_KEY = "sb\_publishable\_EY62DfJvC5ZlAPXORsc36w\_2EgN9937";      // the anon / publishable key
```

* The **anon / publishable key is safe** to put in frontend code and commit to GitHub. Row Level Security protects the data.
* **NEVER** use or commit the `service\_role` / secret key.

Every request needs these headers:

```javascript
const headers = {
  "apikey": SUPABASE\_KEY,
  "Content-Type": "application/json"
};
```

## Rules enforced by the database

|Table|Read|Insert|Update / Delete|
|-|-|-|-|
|`places`|anyone|anyone, **only with `verified = false`**|blocked|
|`ratings`|anyone|anyone|blocked|

## `places` columns

|Column|Type|Notes|
|-|-|-|
|id|integer|auto-generated, do not send|
|name|text|required|
|category|text|required, one of: `restaurant`, `cafe`, `library`, `park`, `coworking`, `clinic`, `bus\_stop`, `tailor`, `theatre`, `date\_spot`|
|lat|number|required|
|lng|number|required|
|price\_level|integer|optional, average Rs per meal|
|description|text|optional|
|osm\_id|text|optional, e.g. `"node/123456"`|
|verified|boolean|defaults to false. Inserts with `true` are rejected|
|created\_at|timestamp|auto-generated, do not send|

## (a) Fetch all places

```javascript
async function getPlaces() {
  const res = await fetch(`${SUPABASE\_URL}/rest/v1/places?select=\*`, { headers });
  if (!res.ok) throw new Error(await res.text());
  return await res.json(); // array of place objects
}
```

## (b) Fetch places by category

```javascript
async function getPlacesByCategory(category) {
  const res = await fetch(
    `${SUPABASE\_URL}/rest/v1/places?select=\*\&category=eq.${encodeURIComponent(category)}`,
    { headers }
  );
  if (!res.ok) throw new Error(await res.text());
  return await res.json();
}

// Example: getPlacesByCategory("cafe")
```

## (c) Insert a new place

```javascript
async function addPlace(place) {
  const res = await fetch(`${SUPABASE\_URL}/rest/v1/places`, {
    method: "POST",
    headers: { ...headers, "Prefer": "return=minimal" },
    body: JSON.stringify({ ...place, verified: false }) // must be false
  });
  if (!res.ok) throw new Error(await res.text());
  return true; // 201 with empty body = success
}

// Example:
// addPlace({
//   name: "Chai Corner",
//   category: "cafe",
//   lat: 10.0285,
//   lng: 76.3290,
//   price\_level: 120,
//   description: "Cheap tea and snacks"
// });
```

## (d) Fetch all ratings

```javascript
async function getRatings() {
  const res = await fetch(`${SUPABASE\_URL}/rest/v1/ratings?select=\*`, { headers });
  if (!res.ok) throw new Error(await res.text());
  return await res.json();
}

// Ratings for one place:
// `${SUPABASE\_URL}/rest/v1/ratings?select=\*\&place\_key=eq.${encodeURIComponent(key)}`
```

## (e) Insert a rating

`ratings` columns: `place\_key` (text, required), `affordability`, `crowd`, `seating`, `cleanliness` (each an integer 1 to 5), `comment` (optional, max 140 characters). `id` and `created\_at` are automatic.

```javascript
async function addRating(rating) {
  const res = await fetch(`${SUPABASE\_URL}/rest/v1/ratings`, {
    method: "POST",
    headers: { ...headers, "Prefer": "return=minimal" },
    body: JSON.stringify(rating)
  });
  if (!res.ok) throw new Error(await res.text());
  return true;
}

// Example:
// addRating({
//   place\_key: "node/123456",
//   affordability: 4,
//   crowd: 3,
//   seating: 5,
//   cleanliness: 4,
//   comment: "Good value, quiet in the afternoon"
// });
```

## Common errors

|Status|Meaning|
|-|-|
|401|Wrong or missing `apikey`|
|400|Invalid data (bad category, score outside 1 to 5, comment over 140 characters, missing required field)|
|401/403 with "row-level security"|Tried to insert a place with `verified = true`|
|404|Wrong table name or URL|



