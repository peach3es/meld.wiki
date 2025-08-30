# Welcome to the Meld Wiki

**Meld** is a collaborative web application designed for tracking shared contributions and goals.  
It allows multiple users (partners, friends, or teams) to create shared "jars," add inputs (income, expenses, or contributions), and work together toward savings or milestone objectives.

---

## 1.🛠 Tech Stack

- **Frontend**
  - Next.js (React framework)
  - TypeScript (type safety across frontend & backend)
  - Tailwind CSS (styling)
  - Zustand (lightweight state management, optional)

- **Backend**
  - Next.js API Routes (serverless functions hosted on Vercel)
  - Future integration with external Banking APIs

- **Database**
  - Supabase (PostgreSQL + Authentication)
  - Prisma ORM (database access & schema management)

- **Authentication**
  - Supabase Auth (user login, registration, JWT-based access control)

- **Testing**
  - Vitest (unit/component functionality)
  - Cypress (end-to-end user flow testing)

- **Deployment & CI/CD**
  - Vercel (hosting frontend + API routes)
  - GitHub Actions (CI/CD pipeline with linting, type checking, tests, and deploys)

---

## 2.🏗 Architecture

The diagram below shows how the different technologies interact across the system:

<img width="819" height="839" alt="Meld Arch" src="https://github.com/user-attachments/assets/dabfbabf-9a62-498c-a2db-ab2bb5f06cc9" />

---

## 3.📌 Summary

Meld is built as a modern, scalable full-stack application with strong testing and deployment workflows.  
Its focus is simplicity, collaboration, and transparency while maintaining flexibility for future integrations.