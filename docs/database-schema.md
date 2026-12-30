# BlockVault — Database Schema

Version: 1.0
Database: PostgreSQL

## 1. Overview

BlockVault uses PostgreSQL to store structured application data.
Uploaded file contents are stored separately on the local filesystem.

## 2. Tables

### users
- id: UUID, Primary Key
- username: VARCHAR(50), NOT NULL
- email: VARCHAR(255), UNIQUE, NOT NULL
- password_hash: TEXT, NOT NULL
- created_at: TIMESTAMP
- updated_at: TIMESTAMP

### galleries
- id: UUID, Primary Key
- user_id: UUID, Foreign Key -> users.id
- name: VARCHAR(100), NOT NULL
- description: TEXT
- category: VARCHAR(50)
- visibility: VARCHAR(10), CHECK (public/private)
- created_at: TIMESTAMP
- updated_at: TIMESTAMP

### memories
- id: UUID, Primary Key
- gallery_id: UUID, Foreign Key -> galleries.id
- title: VARCHAR(200)
- description: TEXT
- memory_type: VARCHAR(20), CHECK (image/document/text)
- content_text: TEXT
- upload_order: INTEGER, NOT NULL
- created_at: TIMESTAMP

### files
- id: UUID, Primary Key
- memory_id: UUID, Foreign Key -> memories.id
- original_filename: VARCHAR(255), NOT NULL
- file_path: TEXT, NOT NULL
- mime_type: VARCHAR(100)
- file_size: BIGINT
- created_at: TIMESTAMP

### minecraft_servers
- id: UUID, Primary Key
- user_id: UUID, Foreign Key -> users.id
- server_name: VARCHAR(100), NOT NULL
- server_identifier: VARCHAR(100), UNIQUE, NOT NULL
- token_hash: TEXT, NOT NULL
- created_at: TIMESTAMP

## 3. Relationships

- One user can own many galleries.
- One user can connect many Minecraft servers.
- One gallery can contain many memories.
- One memory can reference many files.

## 4. Constraints and Rules

- Email addresses must be unique.
- Gallery visibility must be public or private.
- Memory type must be image, document or text.
- Upload order must be unique within a gallery.
- Deleting a gallery cascades to its memories and file records.
- Deleting a user cascades to their galleries and servers.
- Public galleries are viewable by other users.
- Only gallery owners can modify their galleries.
- Private galleries are accessible only to their owners.

## 5. Indexes

Planned indexes:
- users.email
- galleries.user_id
- galleries.visibility
- memories.gallery_id
- memories.memory_type
- files.memory_id
- minecraft_servers.user_id

## 6. Storage

Actual uploaded files are stored on the local filesystem.
PostgreSQL stores file metadata and storage paths.

## 7. Future Extensions

- Gallery sharing links.
- AI-generated captions and categories.
- Memory embeddings and semantic search.
- Minecraft world and protected-area configuration.
- Background processing status.
