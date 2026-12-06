# Test Design: PUT, PATCH and DELETE

## Purpose

This document records the practical QA scenarios discussed during the final Postman review. It captures the expected testing logic and assertions, but **does not claim that these requests were executed in Postman**.

## Test environment considerations

The examples discussed used JSONPlaceholder:
- Base URL: `https://jsonplaceholder.typicode.com`
- Resource: `/posts/1`

JSONPlaceholder is a demo API. Its write operations are simulated; successful responses do not prove that changes were persistently stored or that a resource was actually deleted. For persistence verification, use a stateful test API with a known contract.

## PUT — replace an existing resource

**Request**
- Method: `PUT`
- URL: `/posts/1`
- Body:

```json
{
  "id": 1,
  "title": "Updated title",
  "body": "Updated body",
  "userId": 1
}
```

**Checks discussed**
1. Verify the expected status. For updating an existing resource, commonly `200 OK`; if the API creates a missing resource, `201 Created` may be expected according to its contract.
2. Verify that the response contains the expected resource ID.
3. Verify that the returned `title`, `body` and `userId` match the submitted values.
4. If persistence is part of the contract, send a follow-up GET and compare the stored resource with the expected representation.

**QA note:** a success status does not by itself prove that the resource was correctly updated or persisted.

## PATCH — partially update a resource

**Request**
- Method: `PATCH`
- URL: `/posts/1`
- Body:

```json
{
  "title": "New PATCH title"
}
```

**Checks discussed**
1. Verify the contract-defined success status, commonly `200 OK`.
2. Verify that the `title` has the new value.
3. Verify that the resource ID remains `1`.
4. Verify that fields not included in the patch, such as `body` and `userId`, remain unchanged.

**Suggested test flow**
1. Send GET before PATCH and save the original resource representation.
2. Send PATCH with only the field intended to change.
3. Compare the response with the expected changed field and unchanged fields.
4. If the API supports persistent updates, send GET again and verify the stored representation.

The initial GET can be a separate request in the collection. It does not have to be implemented as a Pre-request Script.

## DELETE — remove a resource

**Request**
- Method: `DELETE`
- URL: `/posts/1`

**Checks discussed**
1. Verify the status defined by the API contract. Common responses are `200 OK` with a response body or `204 No Content` without a body.
2. Do not assume that every successful DELETE response must have an empty body; that expectation specifically applies to a no-content response such as 204.
3. Send a follow-up GET for the same resource.
4. For a hard delete, commonly expect `404 Not Found`. Confirm the exact expected behavior from the API contract; some APIs use soft deletion or return another response.

## Execution status

**Status: test design reviewed; not executed as a saved Postman exercise.**

The user correctly explained the core QA reasoning:
- PUT requires checking the returned resource data, not only the status.
- PATCH should change the requested field while preserving unrelated fields; a pre-update GET provides a baseline for comparison.
- DELETE should be checked through a subsequent GET, rather than assuming that a successful DELETE status proves removal.

No execution screenshots, Runner report, or persistent-state verification are attached for these three scenarios.
