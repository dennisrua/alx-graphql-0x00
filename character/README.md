Rick and Morty GraphQL API Explorer - Character Queries
📋 Project Overview
This project is part of the ALX GraphQL Learning Path focused on mastering GraphQL fundamentals. In this module, we learn to write precise GraphQL queries to fetch specific character data from the Rick and Morty API.

🎯 Learning Objectives
Construct precise GraphQL queries to request specific data

Understand and use arguments (like id) to filter results

Structure queries to include only necessary fields (avoid over-fetching)

Differentiate between querying for single items vs lists

📁 File Structure
text
alx-graphql-0x00/
└── character/
    ├── README.md                          # This file
    ├── character-id-1.graphql             # Query for Rick Sanchez (ID: 1)
    ├── character-id-1-output.json         # Expected output for ID 1
    ├── character-id-2.graphql             # Query for Morty Smith (ID: 2)
    ├── character-id-2-output.json         # Expected output for ID 2
    ├── character-id-3.graphql             # Query for Summer Smith (ID: 3)
    ├── character-id-3-output.json         # Expected output for ID 3
    ├── character-id-4.graphql             # Query for Beth Smith (ID: 4)
    └── character-id-4-output.json         # Expected output for ID 4
🔍 Query Details
GraphQL Query Structure
All queries follow this pattern:

graphql
query GetCharacter {
  character(id: [ID]) {
    id
    name
    status
    species
    type
    gender
  }
}
Character Information
Character	ID	Name	Status	Species	Type	Gender
Rick Sanchez	1	Rick Sanchez	Alive	Human	(empty)	Male
Morty Smith	2	Morty Smith	Alive	Human	(empty)	Male
Summer Smith	3	Summer Smith	Alive	Human	(empty)	Female
Beth Smith	4	Beth Smith	Alive	Human	(empty)	Female
🛠️ How to Test Queries
Method 1: Online GraphQL Playground (Recommended)
Visit the API Endpoint:

text
https://rickandmortyapi.com/graphql
Test a Query:

Copy the content from character-id-1.graphql

Paste into the left panel of the GraphQL playground

Click the "Play" button (▶️)

View results in the right panel

Expected Response:

json
{
  "data": {
    "character": {
      "id": "1",
      "name": "Rick Sanchez",
      "status": "Alive",
      "species": "Human",
      "type": "",
      "gender": "Male"
    }
  }
}
Method 2: Using curl (Command Line)
bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"query { character(id: 1) { id name status species type gender } }"}' \
  https://rickandmortyapi.com/graphql
Method 3: Using JavaScript Fetch API
javascript
const query = `
  query GetCharacter {
    character(id: 1) {
      id
      name
      status
      species
      type
      gender
    }
  }
`;

fetch('https://rickandmortyapi.com/graphql', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({ query }),
})
.then(response => response.json())
.then(data => console.log(data));
📚 GraphQL Concepts Demonstrated
1. Field Selection
We explicitly request only the fields we need:

graphql
{
  id
  name
  status
  species
  type
  gender
}
2. Arguments
Using the id argument to filter results:

graphql
character(id: 1)  # Gets character with ID 1
3. Query Structure
query - Operation type

GetCharacter - Operation name (optional but recommended)

character - Field from the schema

{ fields } - Selection set

🔄 Expected Output Format
All output files follow this JSON structure:

json
{
  "data": {
    "character": {
      "id": "string",
      "name": "string", 
      "status": "string",
      "species": "string",
      "type": "string",
      "gender": "string"
    }
  }
}
🐛 Common Issues & Solutions
Issue: "Cannot query field 'character' on type 'Query'"
Solution: Verify you're using the correct field name. The Rick and Morty API uses character (singular) for single character queries.

Issue: Empty "type" field
Solution: This is expected! Many characters don't have a special type, so the field returns empty string.

Issue: Query returns null
Solution: Check if the character ID exists. Valid IDs are 1-826 for characters.

🚀 Next Steps in Learning Path
After mastering single character queries, you'll typically progress to:

Querying multiple characters using charactersByIds

Pagination with characters(page: Int)

Adding related fields like origin, location, episode

Frontend integration with React and Apollo Client

📖 Additional Resources
Rick and Morty GraphQL API Documentation

GraphQL Official Documentation

GraphQL Query Best Practices

👨‍💻 Author
ALX GraphQL Learning Path
Project: Rick and Morty API Explorer