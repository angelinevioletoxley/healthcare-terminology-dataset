docs/database_schema.md
# Database Schema

## Healthcare Terminology Dataset

### Database Engine
SQLite

### Architecture
Relational database

## 1. Terms

Stores the primary biomedical terminology records.

| Column | Type | Constraint |
|---|---|---|
| term_id | TEXT | PRIMARY KEY |
| term_en | TEXT | NOT NULL |
| term_idn | TEXT | Nullable |
| definition_en | TEXT | NOT NULL |
| definition_idn | TEXT | Nullable |
| category | TEXT | NOT NULL |
| content_hash | TEXT | NOT NULL |

## 2. Synonyms

Stores alternative expressions for terminology.

| Column | Type | Constraint |
|---|---|---|
| synonym_id | INTEGER | PRIMARY KEY |
| term_id | TEXT | FOREIGN KEY |
| synonym | TEXT | NOT NULL |
| language | TEXT | NOT NULL |

## 3. Sources

Stores information about terminology sources.

| Column | Type | Constraint |
|---|---|---|
| source_id | INTEGER | PRIMARY KEY |
| source_name | TEXT | NOT NULL |
| source_url | TEXT | Nullable |
| license | TEXT | Nullable |

## 4. Term Sources

Connects terminology records with their sources.

| Column | Type | Constraint |
|---|---|---|
| term_id | TEXT | FOREIGN KEY |
| source_id | INTEGER | FOREIGN KEY |

Composite primary key: (term_id, source_id)

## Relationships

- One term can have multiple synonyms.
- One term can have multiple sources.
- One source can support multiple terms.

## Data Integrity

- Primary keys must be unique.
- Foreign keys must be valid.
- SHA-256 is used for content integrity.
- Foreign key enforcement must be enabled in SQLite.
