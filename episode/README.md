# Character Pagination Queries

This directory contains GraphQL queries to fetch paginated lists of characters from the Rick and Morty API.

## Files:

- `characters-page-1.graphql` - Query for page 1 of characters
- `characters-page-2.graphql` - Query for page 2 of characters
- `characters-page-3.graphql` - Query for page 3 of characters
- `characters-page-4.graphql` - Query for page 4 of characters

Each query file is accompanied by a JSON file showing the expected output structure.

## Query Structure:

All queries follow the same pattern:
```graphql
query GetCharacters {
  characters(page: [PAGE_NUMBER]) {
    info {
      count
      pages
      next
      prev
    }
    results {
      id
      name
      status
      species
      type
      gender
    }
  }
}
Fields Explanation:
info: Pagination metadata

count: Total number of characters

pages: Total number of pages

next: Next page number (null if no next page)

prev: Previous page number (null if no previous page)

results: Array of character objects with basic info

How to Test:
Visit: https://rickandmortyapi.com/graphql
Copy any query and execute to see paginated results.