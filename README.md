# FlySmart – Frontend

React-based UI for the FlySmart credit card recommendation platform.

## Tech Stack

- **Framework:** React.js
- **API:** REST (connects to flysmart-backend)
- **Auth:** JWT (stored in memory/context)

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

```bash
git clone https://github.com/your-username/flysmart-frontend.git
cd flysmart-frontend
npm install
```

### Environment Variables

Create a `.env` file in the root directory:

```env
REACT_APP_API_BASE_URL=http://localhost:8080/api
```

### Run Locally

```bash
npm start
```

The app starts at `http://localhost:3000`.

## Project Structure

```
flysmart-frontend/
├── public/
├── src/
│   ├── api/            # Axios/fetch wrappers for backend calls
│   ├── components/     # Reusable UI components
│   ├── context/        # Auth context, user state
│   ├── pages/          # Route-level page components
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   ├── Dashboard.jsx
│   │   ├── Cards.jsx
│   │   └── Recommend.jsx
│   ├── utils/          # Helpers, formatters
│   ├── App.jsx
│   └── index.js
```

## Core User Flow

1. Register / Login
2. Add up to 4 credit cards
3. Enter flight booking details (amount, airline, platform)
4. View best card recommendation with estimated savings
5. See breakdown of reward points, cashback, and discounts
