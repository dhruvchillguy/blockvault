# BlockVault — Technical Architecture

Version: 1.0

## 1. Project Overview

BlockVault is an AI-powered Minecraft Digital Memory Museum.
Users can upload photos, documents and text to create digital
memory galleries. These galleries can eventually be represented
inside Minecraft Java Edition worlds.

## 2. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React + Vite |
| Backend | Python + FastAPI |
| Database | PostgreSQL |
| File Storage | Local Filesystem |
| AI | Python integrated into FastAPI |
| Minecraft | Java + Paper API |
| Infrastructure | Docker Compose |

## 3. System Architecture

React frontend communicates with the FastAPI backend through
HTTP APIs.

FastAPI coordinates:
- PostgreSQL for structured data.
- Local filesystem for uploaded files.
- Integrated Python AI modules for memory analysis.
- Minecraft Paper plugins through authenticated APIs.

The Minecraft plugin never accesses PostgreSQL directly.

## 4. Frontend

Technology: React + Vite

Responsibilities:
- User interface.
- Gallery creation and management.
- Memory uploads.
- Gallery browsing.
- Communication with backend APIs.

## 5. Backend

Technology: Python + FastAPI

Responsibilities:
- Authentication and authorisation.
- Gallery management.
- Memory management.
- File upload and validation.
- Database operations.
- Minecraft API communication.
- AI integration.

AI modules will initially live inside the backend but remain
separated from the API and business logic.

## 6. Database

Technology: PostgreSQL

Initial tables:
- users
- galleries
- memories
- files
- minecraft_servers

Relationships:
- One user can own multiple galleries.
- One gallery can contain multiple memories.
- One memory can reference multiple files.
- One user can connect multiple Minecraft servers.

## 7. File Storage

Uploaded files will initially be stored on the local filesystem.

Proposed structure:

storage/
  users/
    user-id/
      galleries/
        gallery-id/
          images/
          documents/

PostgreSQL stores file metadata and storage paths.
Actual file contents remain in filesystem storage.

## 8. AI Architecture

AI is integrated into the FastAPI application for the MVP.

Planned capabilities:
- Image classification and categorisation.
- Image caption generation.
- Embedding generation.
- Semantic memory search.
- Document analysis and question answering.

AI code will be organised into independent Python modules.
Heavy processing may move to background workers later.

## 9. Minecraft Integration

Technology: Java + Paper API.

The Minecraft plugin communicates with FastAPI through
authenticated HTTP APIs.

Responsibilities:
- Register and authenticate servers.
- Retrieve gallery information.
- Receive authorised construction instructions.
- Generate gallery structures.
- Respect user-provided protected home coordinates.

The plugin does not directly access the database.

## 10. Security

- Authentication and authorisation for user operations.
- Server authentication for Minecraft integrations.
- File type and size validation.
- Environment variables for secrets.
- Access controls for private galleries and memories.
- Protected coordinates must be enforced during construction.

## 11. Future Improvements

- Cloud/object storage.
- Background AI processing.
- Mobile application.
- Google Drive integration.
- Advanced Minecraft gallery generation.
- Temporary world backup generation.
