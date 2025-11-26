---
argument-hint: "<type-or-model> [count]"
description: "Generate realistic test data from types or schemas"
model: claude-opus-4-5-20251101
allowed-tools: ["Bash", "Read", "Write", "Edit", "Glob", "Grep", "AskUserQuestion"]
---

**If `$ARGUMENTS` is empty or not provided:**

Analyze project types and offer to generate mock data.

**Usage:** `/mock-data <type-or-model> [count]`

**Examples:**

- `/mock-data User 10` - Generate 10 mock users
- `/mock-data Order` - Generate mock orders
- `/mock-data --factory User` - Create factory function
- `/mock-data --seed` - Generate database seed file
- `/mock-data --all` - Generate mocks for all models

**Workflow:**

1. Find types/models in project
2. Analyze field types and constraints
3. Generate realistic data
4. Output as JSON, factory, or seed file

What would you like to generate mock data for?

---

**If `$ARGUMENTS` is provided:**

Generate mock data for the specified type.

## Configuration

Parse arguments:

- **Type/Model**: Name of type or model
- **Count**: Number of records (default: 5)
- **Format**: --json, --factory, --seed

## Steps

1. **Find Type Definitions**

   ```bash
   # TypeScript interfaces/types
   rg "interface\s+$TYPE|type\s+$TYPE" --type=ts -A 20

   # Prisma models
   rg "model\s+$TYPE" schema.prisma -A 20

   # TypeORM entities
   rg "class\s+$TYPE" --type=ts -A 30 | grep -A 30 "@Entity"

   # Zod schemas
   rg "$TYPE.*z\.(object|string|number)" --type=ts
   ```text

2. **Parse Type Structure**

   Extract:
   - Field names
   - Field types (string, number, boolean, Date, etc.)
   - Optional fields
   - Constraints (unique, min/max, format)
   - Relations to other types

   Example parsed structure:

   ```json
   {
     "name": "User",
     "fields": [
       { "name": "id", "type": "string", "format": "uuid" },
       { "name": "email", "type": "string", "format": "email", "unique": true },
       { "name": "name", "type": "string" },
       { "name": "age", "type": "number", "min": 0, "max": 120 },
       { "name": "createdAt", "type": "Date" },
       { "name": "role", "type": "enum", "values": ["admin", "user", "guest"] }
     ]
   }
   ```text

3. **Generate Realistic Data**

   Use appropriate generators for each type:

   | Type | Generator | Example |
   |------|-----------|---------|
   | id/uuid | UUID v4 | `550e8400-e29b-41d4-a716-446655440000` |
   | email | Realistic email | `alice.smith@example.com` |
   | name | Full name | `Alice Smith` |
   | firstName | First name | `Alice` |
   | lastName | Last name | `Smith` |
   | phone | Phone number | `+1-555-123-4567` |
   | address | Street address | `123 Main St` |
   | city | City name | `San Francisco` |
   | country | Country | `United States` |
   | date | ISO date | `2025-01-15T10:30:00Z` |
   | boolean | true/false | `true` |
   | number | Random int | `42` |
   | price | Currency | `99.99` |
   | url | Valid URL | `https://example.com` |
   | avatar | Image URL | `https://i.pravatar.cc/150?u=1` |
   | paragraph | Lorem text | `Lorem ipsum dolor...` |
   | slug | URL slug | `my-first-post` |

4. **Handle Relationships**

   For foreign keys and relations:
   - Generate parent records first
   - Use valid IDs from parent records
   - Maintain referential integrity

   ```typescript
   // Generate users first
   const users = generateUsers(5);

   // Then orders referencing users
   const orders = generateOrders(10, users);
   ```text

5. **Generate Output**

   ### JSON Format

   ```json
   {
     "users": [
       {
         "id": "550e8400-e29b-41d4-a716-446655440000",
         "email": "alice.smith@example.com",
         "name": "Alice Smith",
         "age": 28,
         "role": "admin",
         "createdAt": "2025-01-15T10:30:00Z"
       },
       {
         "id": "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
         "email": "bob.jones@example.com",
         "name": "Bob Jones",
         "age": 35,
         "role": "user",
         "createdAt": "2025-01-14T08:15:00Z"
       }
     ]
   }
   ```text

   ### Factory Function

   ```typescript
   // src/test/factories/user.factory.ts
   import { faker } from '@faker-js/faker';
   import { User } from '../../types';

   export const createMockUser = (overrides: Partial<User> = {}): User => ({
     id: faker.string.uuid(),
     email: faker.internet.email(),
     name: faker.person.fullName(),
     age: faker.number.int({ min: 18, max: 80 }),
     role: faker.helpers.arrayElement(['admin', 'user', 'guest']),
     createdAt: faker.date.recent(),
     ...overrides,
   });

   export const createMockUsers = (count: number): User[] =>
     Array.from({ length: count }, () => createMockUser());
   ```text

   ### Database Seed File

   ```typescript
   // prisma/seed.ts
   import { PrismaClient } from '@prisma/client';

   const prisma = new PrismaClient();

   const users = [
     {
       id: '550e8400-e29b-41d4-a716-446655440000',
       email: 'alice@example.com',
       name: 'Alice Smith',
       role: 'admin',
     },
     {
       id: '6ba7b810-9dad-11d1-80b4-00c04fd430c8',
       email: 'bob@example.com',
       name: 'Bob Jones',
       role: 'user',
     },
   ];

   async function main() {
     console.log('Seeding database...');

     for (const user of users) {
       await prisma.user.upsert({
         where: { email: user.email },
         update: {},
         create: user,
       });
     }

     console.log('Seeding complete.');
   }

   main()
     .catch(console.error)
     .finally(() => prisma.$disconnect());
   ```text

   ### Fixtures File

   ```typescript
   // src/test/fixtures/users.ts
   import { User } from '../../types';

   export const mockUsers: User[] = [
     {
       id: '1',
       email: 'alice@example.com',
       name: 'Alice Smith',
       age: 28,
       role: 'admin',
       createdAt: new Date('2025-01-15T10:30:00Z'),
     },
     // ... more users
   ];

   export const mockAdmin = mockUsers[0];
   export const mockRegularUser = mockUsers.find(u => u.role === 'user');
   ```text

6. **Generate Related Data**

   If requested or if relations exist:

   ```markdown
   ## Generated Data

   ### Users (5)
   | id | email | name |
   |----|-------|------|
   | u1 | alice@... | Alice Smith |
   | u2 | bob@... | Bob Jones |

   ### Orders (10)
   | id | userId | total |
   |----|--------|-------|
   | o1 | u1 | $99.99 |
   | o2 | u1 | $149.99 |
   | o3 | u2 | $29.99 |

   ### OrderItems (25)
   | id | orderId | productId | quantity |
   |----|---------|-----------|----------|
   | i1 | o1 | p1 | 2 |
   ```text

7. **Output Summary**

   ```markdown
   # Mock Data Generated

   ## Type: User

   **Count**: 10 records
   **Format**: Factory function

   ## Files Created

   | File | Description |
   |------|-------------|
   | src/test/factories/user.factory.ts | Factory function |
   | src/test/fixtures/users.json | JSON fixtures |

   ## Usage

   ```typescript
   import { createMockUser, createMockUsers } from '@/test/factories';

   // Single user
   const user = createMockUser();

   // Multiple users
   const users = createMockUsers(10);

   // With overrides
   const admin = createMockUser({ role: 'admin' });
   ```text

   ## Sample Data

   ```json
   {
     "id": "550e8400-e29b-41d4-a716-446655440000",
     "email": "alice.smith@example.com",
     "name": "Alice Smith"
   }
   ```text

   ```text

## Output Formats

| Format | Use Case |
|--------|----------|
| --json | Static fixtures |
| --factory | Dynamic test data |
| --seed | Database seeding |
| --fixtures | Test file imports |

## Field Type Mapping

| Type | Generated |
|------|-----------|
| string | Context-aware text |
| number | Random within constraints |
| boolean | Random true/false |
| Date | Recent dates |
| enum | Random from values |
| array | Multiple items |
| relation | Valid foreign keys |

## Notes

- Respects unique constraints
- Handles nullable fields
- Generates valid relations
- Uses realistic data patterns
- Deterministic option for reproducible tests
