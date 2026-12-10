 Application Architecture

STORYNORA consists of several logical layers.

Frontend

Responsible for:

Public landing pages.

Authentication.

User workspace.

Advent Calendars.

Memory Walls.

Theme selection.

Photo viewing.

Collaboration interfaces.

PDF and QR experiences.

Backend

Responsible for:

Authentication.

Session management.

User and resource management.

Permissions.

Invitations.

Scheduling.

Content access.

Media uploads.

Signed URLs.

Comments and reactions.

Time Capsule enforcement.

Notifications.

Database

PostgreSQL stores application records, relationships, permissions and resource metadata.

Object Storage

Private object storage is intended to hold original media and generated derivatives.