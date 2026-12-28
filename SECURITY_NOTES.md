# Security baseline – 2026-12-22

- Anonymous `GET /recipes`  
  - Outcome: Returns **all** recipes, including `"is_public": false` entries like `id: 3 "Secret family hot sauce"`.

- Anonymous `PATCH /recipes/2` (or `PUT`, whichever you used)  
  - Outcome: Successfully changed recipe title to `"Hacked Oats"` and stored the change.

- Anonymous `DELETE /recipes/2`  
  - Outcome: Returned `204 NO CONTENT` and recipe `id: 2` disappeared from subsequent `GET /recipes` responses.