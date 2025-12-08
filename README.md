# 🏡 Real Estate Management Platform

A modern, full-stack real estate management solution built with **Next.js 15**, designed to bridge the gap between property managers and tenants. This application provides a seamless experience for listing properties, managing applications, and searching for residences with interactive maps.

## ✨ Key Features

### 🏢 For Property Managers
- **Dashboard Hub**: A centralized dashboard to oversee all properties and tenant applications.
- **Property Management**: 
  - Create and edit detailed property listings.
  - Upload high-quality images using FilePond.
  - Manage property availability and details.
- **Application Review**: 
  - View incoming tenant applications.
  - Approve or reject applications with a single click.
  - View applicant details and status.
- **Settings**: Configure manager profile and preferences.

### 🏠 For Tenants
- **Advanced Search**: 
  - Filter properties by location, price, size, and amenities.
  - **Interactive Map**: Integrated **Mapbox** view to explore properties geographically.
- **Property Details**: 
  - View comprehensive property information, amenities, and photo galleries.
  - Contact managers directly via the platform.
- **Application Tracking**: 
  - Submit applications for properties.
  - Track the real-time status of submitted applications.
- **Favorites**: Save properties to a wishlist for later viewing.
- **My Residences**: View details of currently rented properties.

### 🔐 Security & Architecture
- **Authentication**: Secure sign-up and sign-in powered by **AWS Amplify Cognito**.
- **Role-Based Access Control (RBAC)**: Distinct routes and features for `Manager` and `Tenant` roles.
- **Responsive Design**: Mobile-first interface built with **Tailwind CSS** and **Shadcn UI**.
- **State Management**: Robust global state management using **Redux Toolkit**.

## 🛠️ Tech Stack

### Core
- **Framework**: [Next.js 15](https://nextjs.org/) (App Router)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Library**: [React 19](https://react.dev/)

### Styling & UI
- **CSS Framework**: [Tailwind CSS](https://tailwindcss.com/)
- **Component Library**: [Shadcn UI](https://ui.shadcn.com/) / [Radix UI](https://www.radix-ui.com/)
- **Icons**: [Lucide React](https://lucide.dev/), [FontAwesome](https://fontawesome.com/)
- **Animations**: [Framer Motion](https://www.framer.com/motion/)

### State & Data
- **State Management**: [Redux Toolkit](https://redux-toolkit.js.org/)
- **API Integration**: [RTK Query](https://redux-toolkit.js.org/rtk-query/overview)
- **Forms**: [React Hook Form](https://react-hook-form.com/) + [Zod](https://zod.dev/) (Validation)

### Services & Tools
- **Authentication**: [AWS Amplify](https://docs.amplify.aws/)
- **Maps**: [Mapbox GL JS](https://www.mapbox.com/)
- **File Uploads**: [FilePond](https://pqina.nl/filepond/)
- **Date Handling**: [date-fns](https://date-fns.org/)

## 📂 Project Structure

```bash
src/
├── app/                    # Next.js App Router
│   ├── (auth)/             # Authentication pages (signin, signup)
│   ├── (dashboard)/        # Protected dashboard routes
│   │   ├── managers/       # Manager-specific views (properties, applications)
│   │   └── tenants/        # Tenant-specific views (favorites, residences)
│   ├── (nondashboard)/     # Public routes
│   │   ├── landing/        # Landing page components
│   │   └── search/         # Search & Map functionality
│   ├── globals.css         # Global styles
│   └── layout.tsx          # Root layout
├── components/             # Reusable UI components
│   ├── ui/                 # Shadcn UI primitives (buttons, inputs, etc.)
│   └── ...                 # Feature-specific components
├── lib/                    # Utilities
│   ├── constants.ts        # App constants
│   ├── schemas.ts          # Zod validation schemas
│   └── utils.ts            # Helper functions
├── state/                  # Redux store configuration
│   ├── api.ts              # API slice definitions
│   └── index.ts            # Store setup
└── types/                  # TypeScript type definitions
```

## 🚀 Getting Started

### Prerequisites
Ensure you have the following installed:
- **Node.js** (v18.17.0 or later)
- **npm** or **yarn**

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Leyla-la/real_estate_frontend.git
   cd real_estate_frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Environment Configuration**
   Create a `.env.local` file in the root directory. You will need to configure the following variables:

   ```env
   # AWS Amplify Configuration
   NEXT_PUBLIC_AWS_PROJECT_REGION=us-east-1
   NEXT_PUBLIC_AWS_COGNITO_IDENTITY_POOL_ID=...
   NEXT_PUBLIC_AWS_COGNITO_REGION=...
   NEXT_PUBLIC_AWS_USER_POOLS_ID=...
   NEXT_PUBLIC_AWS_USER_POOLS_WEB_CLIENT_ID=...

   # Mapbox Configuration
   NEXT_PUBLIC_MAPBOX_TOKEN=pk.eyJ...

   # API Configuration
   NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📜 Scripts

| Script | Description |
| :--- | :--- |
| `npm run dev` | Starts the development server with hot-reloading. |
| `npm run build` | Creates an optimized production build. |
| `npm run start` | Runs the production server locally. |
| `npm run lint` | Runs ESLint to check for code quality issues. |

## 🤝 Contributing

Contributions are welcome! Please follow these steps:
1. Fork the repository.
2. Create a new branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'feat: Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

## 📄 License

This project is licensed under the MIT License.
