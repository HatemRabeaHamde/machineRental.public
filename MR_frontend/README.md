# Machine Renter Frontend

Machine Renter is a responsive React dashboard and marketplace interface for browsing, managing, and booking heavy machines. The frontend is built with Vite, React, Redux Toolkit, Tailwind CSS, and a centralized API configuration layer.

This repository contains the client application only. It consumes the Laravel API provided by the backend service.

## Key Features

- Public machine marketplace with filtering, machine details, and booking entry points.
- Authentication flows for renters, companies, and administrators.
- Role-based dashboard layouts for admin, company, and renter users.
- Machine management flows including creation, update, deletion, and image upload.
- Booking management with status updates and distance-based calculations.
- Category and sub-category management for admin workflows.
- Internationalization-ready setup using `i18next` and locale folders.
- Centralized API endpoint mapping to avoid scattered hardcoded URLs.

## Tech Stack

- React 19
- Vite
- Redux Toolkit
- React Router
- Tailwind CSS
- Axios
- React Hook Form
- i18next / react-i18next
- Recharts
- Radix UI primitives

## Project Structure

```text
src/
├── components/          # Shared UI and feature components
├── config/              # Environment configuration
├── contexts/            # React context providers
├── Helpers/             # Shared helpers and constants
├── hooks/               # Reusable custom hooks
├── il8n/                # Localization setup and locale files
├── layouts/             # Public and dashboard layout shells
├── pages/               # Page-level route components
├── slices/              # Redux Toolkit feature slices
└── store/               # Store registration and API endpoint maps
```

## Data Flow

```text
Page / Layout
  -> Component
  -> Redux async thunk
  -> Centralized endpoint map
  -> Axios request
  -> Laravel API
  -> Redux state
  -> UI loading / success / error state
```

This keeps API state explicit and makes each feature easier to test, debug, and refactor.

## Environment Variables

Create a local `.env` file from the expected public variables. Do not commit real production values.

```env
VITE_BASE_URL=https://example.com/api
VITE_GOOGLE_MAPS_API_KEY=your_public_browser_key
```

Only public browser-safe variables should use the `VITE_` prefix. Server secrets, private tokens, mail credentials, and database credentials must never be exposed to the frontend.

## Installation

```bash
npm install
```

## Development

```bash
npm run dev
```

## Production Build

```bash
npm run build
```

## Screenshots

These screenshots document the main public flows and authentication screens.

| Home | Machines |
| --- | --- |
| ![Home page](docs/screenshots/home.png) | ![Machines listing page](docs/screenshots/machines.png) |

| Machine Details | Booking Modal |
| --- | --- |
| ![Machine details page](docs/screenshots/view-details.png) | ![Machine booking modal](docs/screenshots/view-details-booking.png) |

| About | Contact |
| --- | --- |
| ![About page](docs/screenshots/about.png) | ![Contact page](docs/screenshots/contact.png) |

| Login | Register |
| --- | --- |
| ![Login page](docs/screenshots/login.png) | ![Register page](docs/screenshots/register.png) |

| Forgot Password | Verify Identity |
| --- | --- |
| ![Forgot password page](docs/screenshots/forgot-password.png) | ![Verify identity page](docs/screenshots/verify-identity.png) |

## Preview Production Build

```bash
npm run preview
```

## Linting

```bash
npm run lint
```

## Example: Centralized Endpoint Mapping

The app keeps API URLs in one layer instead of duplicating endpoint strings across components.

```js
import { baseURL } from "../../Helpers/const/const";

export const privateEndpoints = new Map([
  ["machines", `${baseURL}/machines`],
  ["bookings", `${baseURL}/bookings`],
  ["profile", `${baseURL}/profile`],
]);
```

## Example: Explicit Async State

Redux Toolkit slices model loading, success, and error states clearly. This gives the UI predictable states for forms, dashboards, and async actions.

```js
export const createMachine = createAsyncThunk(
  "machines/createMachine",
  async (payload, { rejectWithValue, getState }) => {
    try {
      const token = getState().saveToken?.token;

      if (!token) {
        return rejectWithValue("Authentication is required.");
      }

      const response = await axios.post(
        privateEndpoints.get("machines"),
        payload,
        { headers: { Authorization: `Bearer ${token}` } }
      );

      return response.data;
    } catch (error) {
      return rejectWithValue(
        error.response?.data?.message || "Request failed."
      );
    }
  }
);
```

## Routing & State Registration

- Routes are organized around public pages and role-specific dashboard layouts.
- Redux reducers are registered in `src/store/store.js`.
- Feature logic lives in slices and hooks instead of being embedded directly inside JSX.

## Localization

The project is prepared for localization through:

- `src/il8n/il8n.js`
- `src/il8n/locales/en`
- `src/il8n/locales/fr`

User-facing strings should be moved to locale files as the UI evolves, so new languages can be added without changing component logic.

## Security Notes

- Never commit `.env` files containing real values.
- Keep backend secrets on the server only.
- Treat Google Maps keys as public browser keys and restrict them by domain in the provider console.
- Prefer httpOnly cookies for sensitive auth tokens in production deployments.
- Avoid logging runtime configuration or user data in production builds.
- Validate all critical authorization decisions on the backend, not the UI.

## Performance Notes

- Vite provides fast local development and optimized production builds.
- Keep large dashboard sections split by route or feature.
- Use skeleton/loading components for long-running API requests.
- Keep image uploads compressed and validated before sending to the API.
- Centralized API state reduces duplicate requests and inconsistent UI state.

## Public Repository Safety

This README intentionally uses placeholder environment values and sanitized code snippets. Do not publish real API domains, credentials, tokens, SMTP settings, database dumps, or private infrastructure details.
