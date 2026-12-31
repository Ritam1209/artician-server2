# ARTICIAN — Art & Design Marketplace

A modern, full-stack platform designed to showcase and explore creative works across art and interior design. ARTICIAN brings together a responsive React interface, a Node.js and Express backend, Neon PostgreSQL database, and Clerk authentication to provide a structured and accessible digital experience.

##  Project Links

- **GitHub Repository:** https://github.com/Ritam1209/artician-server2/
- **Live Backend:** https://artician-server2-1.onrender.com/

> Note: The link above is the deployed backend URL, not necessarily the public frontend application.

##  Key Features

###  Art and Design Categories
- Explore creative content across Sculpture, Painting, and Interior Design.
- Dedicated category pages for organised browsing.
- Featured section to highlight selected creative works.
- Collection section for structured content discovery.

### Authentication and User Access
- User authentication integrated with Clerk.
- Sign-in and sign-up functionality.
- Authentication-aware navigation.
- User profile management through Clerk's user interface.
- Protected access to relevant application areas, where configured.

###  Modern User Interface
- Built with React for a component-based frontend.
- Responsive navigation and mobile-friendly layout.
- Dedicated navigation for major application sections.
- Consistent visual styling with a premium black-and-gold design direction.
- Clear navigation between categories and other sections.

###  Backend and Database
- Node.js and Express.js backend.
- Neon PostgreSQL for database management.
- Separation between frontend and backend responsibilities.
- Environment-based configuration for application credentials and service connections.

## Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript | Application functionality |
| Node.js | Backend runtime |
| Express.js | Backend API framework |
| Neon PostgreSQL | Database |
| Clerk | Authentication and user management |
| CSS | Styling and responsive design |
| Render | Backend deployment |
| Git and GitHub | Version control and source-code management |

##  Project Architecture

```text
ARTICIAN
│
├── Frontend
│   ├── React.js
│   ├── Components
│   ├── Pages
│   ├── Navigation
│   └── Styling
│
├── Backend
│   ├── Node.js
│   ├── Express.js
│   └── API Routes
│
├── Database
│   └── Neon PostgreSQL
│
└── Authentication
    └── Clerk
```

##  Main Application Sections

- **Home:** Main application landing experience.
- **Sculpture:** Sculpture-related content.
- **Painting:** Painting-related content.
- **Interior Design:** Interior design content.
- **Featured:** Highlighted creative content.
- **Collection:** Organised collection of creative works.
- **Authentication:** User sign-in and registration.

##  Getting Started

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Ritam1209/artician-server2.git
cd artician-server2
```

### 2. Install Dependencies

Navigate to the relevant frontend or backend directory and install its dependencies:

```bash
npm install
```

If the frontend and backend are maintained in separate directories, run the command in each directory containing its own `package.json`.

### 3. Configure Environment Variables

Create a `.env` file in the appropriate application directory and configure the required environment variables.

Typical configuration may include:

```env
DATABASE_URL=your_neon_database_connection_string
CLERK_SECRET_KEY=your_clerk_secret_key
```

Configure the Clerk publishable key in the frontend using the environment-variable naming convention required by your build setup.

**Security:** Never commit `.env` files, database credentials, Clerk secret keys, or other private credentials to GitHub.

### 4. Run the Application

Use the development scripts defined in the relevant `package.json` files.

For example, if the project defines a `dev` script:

```bash
npm run dev
```

Run the frontend and backend separately if they use separate development servers.

##  Deployment

The backend is deployed using Render.

The application uses Neon PostgreSQL for database services and Clerk for authentication. Ensure the required environment variables are configured in the deployment environment.

## Project Objective

ARTICIAN aims to provide a structured digital platform for presenting and exploring creative work. The project combines modern frontend development, backend API architecture, database integration, and authentication to demonstrate the development of a full-stack web application.

##  Developer

**Ritam Bhadra**

Full-Stack Web Developer

**Technologies:** React.js, Node.js, Express.js, PostgreSQL, Clerk, JavaScript and CSS.

- GitHub: https://github.com/Ritam1209

 If you find this project interesting, consider exploring the repository and following its development.

**ARTICIAN — Where Art Meets Digital Innovation.**
