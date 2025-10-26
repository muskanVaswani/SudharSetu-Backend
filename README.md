# 🏆 SudharSetu - Backend Documentation

This repository is the backend component for the **SudharSetu** project, submitted for the Hackarena hackathon.

### Architectural Approach

For the purposes of this hackathon, this project was developed as a **frontend-only application** with a mocked backend to deliver a complete and interactive user experience. The application's state and data (like the list of complaints) are managed on the client-side within React's Context API.

The live frontend application can be viewed and tested [here](DEPLOYED_LINK_HERE). <!-- You will add this link later -->
The frontend repository can be found [here](LINK_TO_YOUR_FRONTEND_REPO). <!-- Add the link to your frontend repo -->

### Proposed Backend Specification

If this project were to be developed into a full-scale production application, the following backend architecture would be implemented using **Node.js + Express** with a **PostgreSQL** database.

#### API Endpoints

The backend would expose a RESTful API with the following endpoints:

*   `GET /api/complaints`: Fetch a list of all complaints. Supports filtering by status, city, or pincode.
*   `GET /api/complaints/:id`: Fetch a single complaint by its ID.
*   `POST /api/complaints`: Create a new complaint. The request body would contain the complaint data (title, description, location, etc.). Photo uploads would be handled via a service like AWS S3 or Cloudinary.
*   `PUT /api/complaints/:id`: Update an existing complaint. Primarily used by admins to change the status and add resolution notes.
*   `POST /api/complaints/:id/upvote`: Increment the `affectedCount` for an existing complaint.
*   `POST /api/auth/login`: Endpoint for admin login.

#### Database Schema

A `complaints` table would be created with the following schema:

```sql
CREATE TABLE complaints (
    id VARCHAR(255) PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    photo_url VARCHAR(255) NOT NULL,
    latitude DECIMAL(10, 8) NOT NULL,
    longitude DECIMAL(11, 8) NOT NULL,
    full_address TEXT,
    status VARCHAR(50) NOT NULL CHECK (status IN ('Pending', 'In Progress', 'Resolved')),
    submitted_at TIMESTAMPTZ DEFAULT NOW(),
    resolution_notes TEXT,
    complaint_type VARCHAR(100),
    impact VARCHAR(100),
    affected_count INTEGER DEFAULT 1
);
