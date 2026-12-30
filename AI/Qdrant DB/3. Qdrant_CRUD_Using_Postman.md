# Qdrant CRUD Using Postman

These notes explain how to manage Qdrant collections and points directly from Postman.

**Local Qdrant URL:** `http://localhost:6333`  
**Dashboard:** `http://localhost:6333/dashboard#/collections`

> Important: The dashboard is a user interface. Postman sends HTTP requests to the Qdrant REST API at `http://localhost:6333`.

---

## 1. Postman setup

1. Open Postman and create a new HTTP request.
2. Select the HTTP method (`GET`, `PUT`, `POST`, or `DELETE`).
3. Enter the endpoint URL shown in each section.
4. For requests with a JSON body, select **Body → raw → JSON**.
5. Under **Headers**, Postman should set `Content-Type: application/json` for JSON bodies. If it does not, add it manually.
6. Click **Send**.

For a local Qdrant instance with API-key authentication disabled, no Authorization header is needed. If API-key authentication is enabled, add the `api-key` header with your key.

## 2. Understand collections, points, vectors, and payloads

- **Collection:** A named group of points. Similar to a table in a relational database, but designed for vector search.
- **Point:** One stored item in a collection. A point has an ID, vector, and optionally a payload.
- **Vector:** An array of numbers used for similarity search.
- **Payload:** JSON metadata associated with a point, such as a person's name or department.

Example point:

```json
{
  "id": 1,
  "vector": [0.12, 0.45, 0.78, 0.91],
  "payload": {
    "name": "Rahul",
    "department": "IT"
  }
}
```

The vector dimension must match the collection's configured vector size.

## 3. Create a collection

**Purpose:** Create a new collection named `qdrant_crud_demo`.

- **Method:** `PUT`
- **URL:** `http://localhost:6333/collections/qdrant_crud_demo`
- **Postman:** Body → raw → JSON

### Request body — what goes where

```json
{
  "vectors": {
    "size": 768,
    "distance": "Cosine"
  }
}
```

| JSON property | What it means | What value to use |
|---|---|---|
| `vectors` | Vector configuration for this collection | Keep this object |
| `size` | Number of numeric values in each vector | `768` only if your embedding model returns 768 dimensions |
| `distance` | Similarity metric used to compare vectors | Common choice: `Cosine` |

**Important about `size`:**
- Use `768` if the embedding model you will use produces 768-dimensional vectors.
- Use `4` for the four-number sample vectors in this tutorial.
- The vector size is not the number of records or payload fields.
- Every point inserted into this collection must have a vector with exactly the configured number of dimensions.
- Do not assume all embedding models produce 768 dimensions; check the model's output dimension.

**Important about `distance`:**
- `Cosine`: common for text embeddings.
- `Dot`: dot-product similarity.
- `Euclid`: Euclidean distance.

For the sample CRUD requests below, use `size: 4`, because the example vectors contain four numbers. If you create the collection with `size: 768`, you must replace every sample vector with a real 768-dimensional vector before inserting it.

Example response:

```json
{
  "result": true,
  "status": "ok",
  "time": 0.01
}
```

A successful response means the collection was created. Refresh the Qdrant dashboard to see it.

## 4. List all collections

- **Method:** `GET`
- **URL:** `http://localhost:6333/collections`
- **Body:** None

Example response:

```json
{
  "result": {
    "collections": [
      {
        "name": "qdrant_crud_demo"
      }
    ]
  },
  "status": "ok",
  "time": 0.001
}
```

## 5. Get collection details

- **Method:** `GET`
- **URL:** `http://localhost:6333/collections/qdrant_crud_demo`
- **Body:** None

Use this to inspect the collection configuration and status, including vector settings.

## 6. Insert points (data)

- **Method:** `PUT`
- **URL:** `http://localhost:6333/collections/qdrant_crud_demo/points?wait=true`
- **Postman:** Body → raw → JSON

This request uses four-dimensional vectors, so the collection must have been created with `size: 4`.

```json
{
  "points": [
    {
      "id": 1,
      "vector": [0.12, 0.45, 0.78, 0.91],
      "payload": {
        "name": "Rahul",
        "department": "IT",
        "designation": "Software Developer"
      }
    },
    {
      "id": 2,
      "vector": [0.22, 0.55, 0.68, 0.81],
      "payload": {
        "name": "Amit",
        "department": "HR",
        "designation": "HR Manager"
      }
    }
  ]
}
```

### What goes where?

| JSON property | Meaning |
|---|---|
| `points` | Array of points to insert or upsert |
| `id` | Unique point ID within the collection; integer or UUID |
| `vector` | Numeric embedding array; its length must equal the collection's vector size |
| `payload` | Your JSON data/metadata; add fields relevant to your application |

`wait=true` asks Qdrant to wait for the operation to be applied before returning.

## 7. Retrieve one point by ID

- **Method:** `GET`
- **URL:** `http://localhost:6333/collections/qdrant_crud_demo/points/1`
- **Body:** None

This returns the point whose ID is `1`.

## 8. Retrieve multiple points by IDs

- **Method:** `POST`
- **URL:** `http://localhost:6333/collections/qdrant_crud_demo/points`
- **Postman:** Body → raw → JSON

```json
{
  "ids": [1, 2],
  "with_payload": true,
  "with_vector": true
}
```

| Property | Meaning |
|---|---|
| `ids` | IDs of the points to retrieve |
| `with_payload` | Include payload in the response |
| `with_vector` | Include vectors in the response |

## 9. Update a point

### Option A — replace the complete point using upsert

- **Method:** `PUT`
- **URL:** `http://localhost:6333/collections/qdrant_crud_demo/points?wait=true`
- **Postman:** Body → raw → JSON

```json
{
  "points": [
    {
      "id": 1,
      "vector": [0.15, 0.48, 0.72, 0.95],
      "payload": {
        "name": "Rahul Singh",
        "department": "IT",
        "designation": "Senior Software Developer"
      }
    }
  ]
}
```

Upsert inserts a point if its ID is new. If the ID already exists, it replaces the existing point, including its vector and payload.

### Option B — update only selected payload fields

- **Method:** `POST`
- **URL:** `http://localhost:6333/collections/qdrant_crud_demo/points/payload?wait=true`
- **Postman:** Body → raw → JSON

```json
{
  "payload": {
    "designation": "Technical Lead"
  },
  "points": [1]
}
```

This changes the specified payload field for point `1` without replacing its vector. Other payload fields are retained.

## 10. Delete a point

- **Method:** `POST`
- **URL:** `http://localhost:6333/collections/qdrant_crud_demo/points/delete?wait=true`
- **Postman:** Body → raw → JSON

```json
{
  "points": [2]
}
```

This deletes point ID `2` from the collection. It does not delete the collection.

## 11. Delete a collection

- **Method:** `DELETE`
- **URL:** `http://localhost:6333/collections/qdrant_crud_demo`
- **Body:** None

**Warning:** Deleting a collection removes all points and vectors inside it. This operation is destructive.

Do not use this endpoint on an important collection such as `rag_documents` unless you intentionally want to delete it.

---

## 12. CRUD endpoint quick reference

| Operation | Method | Endpoint |
|---|---|---|
| List collections | GET | `/collections` |
| Create collection | PUT | `/collections/{collectionName}` |
| Get collection details | GET | `/collections/{collectionName}` |
| Delete collection | DELETE | `/collections/{collectionName}` |
| Insert/upsert points | PUT | `/collections/{collectionName}/points?wait=true` |
| Get one point | GET | `/collections/{collectionName}/points/{pointId}` |
| Get points by IDs | POST | `/collections/{collectionName}/points` |
| Update payload fields | POST | `/collections/{collectionName}/points/payload?wait=true` |
| Delete points by IDs | POST | `/collections/{collectionName}/points/delete?wait=true` |

Replace `{collectionName}` and `{pointId}` with actual values. For example, use `qdrant_crud_demo` and `1`.

## 13. Suggested Postman practice order

1. List collections.
2. Create `qdrant_crud_demo` with vector size `4`.
3. Insert Rahul and Amit.
4. Retrieve point `1`.
5. Retrieve points `1` and `2`.
6. Update Rahul's designation using the payload endpoint.
7. Retrieve point `1` again to verify the change.
8. Delete point `2`.
9. Verify point `1` still exists.
10. Delete the demo collection only after finishing the exercise.

## 14. Common errors and checks

| Problem | What to check |
|---|---|
| Connection refused | Confirm Qdrant is running at `localhost:6333` |
| Collection already exists | Choose another collection name or inspect the existing collection |
| Vector dimension mismatch | The vector array length must equal the collection's configured `size` |
| Invalid JSON | In Postman, choose Body → raw → JSON and validate commas/brackets |
| Unauthorized | Check whether API-key authentication is enabled and send the `api-key` header |
| Point not found | Confirm the collection and point ID are correct |
| Collection not found | List collections and verify the collection name |

## 15. Official documentation

- Qdrant REST API: https://api.qdrant.tech/
- Collections: https://qdrant.tech/documentation/manage-data/collections/
- Points: https://qdrant.tech/documentation/manage-data/points/
- Qdrant API reference: https://api.qdrant.tech/api-reference/

---

**Next learning step:** After testing these requests in Postman, implement the same collection and point operations in an ASP.NET Core Web API using Controllers, Services, `HttpClient`, and dependency injection.
