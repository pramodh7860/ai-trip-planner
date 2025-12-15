# 🌍 AI Trip Planner

<div align="center">

![AI Trip Planner](https://img.shields.io/badge/AI-Trip%20Planner-orange?style=for-the-badge)
![React](https://img.shields.io/badge/React-18.3-blue?style=for-the-badge&logo=react)
![Vite](https://img.shields.io/badge/Vite-5.4-purple?style=for-the-badge&logo=vite)
![Supabase](https://img.shields.io/badge/Supabase-Database-green?style=for-the-badge&logo=supabase)

**An intelligent travel planning application powered by Google Gemini AI that creates personalized trip itineraries, hotel recommendations, and booking price comparisons.**

[Features](#-features) • [Installation](#-installation) • [Configuration](#-configuration) • [Usage](#-usage) • [Tech Stack](#-tech-stack)

</div>

---

## ✨ Features

### 🤖 AI-Powered Trip Planning
- **Intelligent Itinerary Generation**: Create detailed day-by-day trip plans using Google Gemini AI
- **Smart Hotel Recommendations**: Get personalized hotel suggestions based on your preferences
- **Dynamic Place Suggestions**: Discover the best places to visit with detailed information

### 💰 Booking Price Comparison
- **Multi-Platform Comparison**: Compare prices across Booking.com, Expedia, Agoda, Hotels.com, Airbnb, and TripAdvisor
- **Best Price Highlighting**: Instantly see which platform offers the best deal
- **Savings Calculator**: View discounts and savings for each booking platform
- **Feature Comparison**: Compare cancellation policies, breakfast inclusion, and other amenities

### 🗺️ Destinations Explorer
- **Curated Destination List**: Browse handpicked destinations with detailed information
- **Advanced Filtering**: Filter by price range, comfort level, type (beach, mountain, city), season, duration, and travel style
- **Quick Trip Creation**: Start planning directly from destination cards

### 👤 User Management
- **Google OAuth Authentication**: Secure login with Google account
- **Account Settings**: Manage your profile, update personal information, and profile picture
- **Trip History**: View and manage all your saved trips in one place

### 🎨 Modern UI/UX
- **Responsive Design**: Beautiful, mobile-first interface that works on all devices
- **Smooth Animations**: Engaging transitions and hover effects
- **Dark Mode Ready**: CSS variables prepared for dark mode implementation
- **Toast Notifications**: User-friendly feedback for all actions

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** (v18 or higher)
- **npm** or **yarn** package manager
- **Google Cloud Account** (for Gemini API)
- **Supabase Account** (for database)
- **Google OAuth Credentials** (for authentication)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ai-trip-planner.git
   cd ai-trip-planner
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   # Google Gemini AI
   VITE_GEMINI_API_KEY=your_gemini_api_key_here

   # Supabase Database
   VITE_SUPABASE_URL=your_supabase_project_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

   # Google OAuth
   VITE_GOOGLE_AUTH_CLIENT_ID=your_google_oauth_client_id

   # Geoapify (for place autocomplete)
   VITE_GEOAPIFY_API_KEY=your_geoapify_api_key
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser**
   
   Navigate to `http://localhost:5173`

---

## ⚙️ Configuration

### Google Gemini API Setup

1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Create a new API key
3. Enable **Generative Language API** in Google Cloud Console
4. Ensure billing is enabled (required even for free tier)
5. Add the API key to your `.env` file

### Supabase Database Setup

1. Create a new project at [Supabase](https://supabase.com)
2. Create a table named `cities` with the following schema:
   ```sql
   CREATE TABLE public.cities (
     id TEXT NOT NULL PRIMARY KEY,
     userselection JSONB NOT NULL,
     tripdata JSONB NOT NULL,
     "userEmail" TEXT NOT NULL,
     created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT timezone('utc'::text, now()),
     updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT timezone('utc'::text, now())
   );

   CREATE INDEX idx_cities_user_email ON public.cities USING btree ("userEmail");
   CREATE INDEX idx_cities_created_at ON public.cities USING btree (created_at DESC);
   ```
3. Copy your project URL and anon key to `.env`

### Google OAuth Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create OAuth 2.0 credentials
3. Add authorized redirect URIs:
   - `http://localhost:5173/create-trip` (development)
   - `https://yourdomain.com/create-trip` (production)
4. Copy the Client ID to your `.env` file

### Geoapify API Setup (Optional)

1. Sign up at [Geoapify](https://www.geoapify.com)
2. Get your API key from the dashboard
3. Add to `.env` for place autocomplete features

---

## 📖 Usage

### Creating a Trip

1. **Sign up or log in** using your Google account
2. Navigate to **Create Trip** from the homepage
3. Fill in your trip details:
   - Destination
   - Travel dates
   - Number of travelers
   - Budget range
   - Travel preferences
4. Click **Generate Trip Plan**
5. Wait for AI to create your personalized itinerary
6. Review and save your trip

### Viewing Your Trips

1. Go to **My Trips** from the navigation menu
2. Browse all your saved trips
3. Click on any trip to view detailed information

### Comparing Booking Prices

1. Open any trip with hotel recommendations
2. Click **Compare Booking Prices** on any hotel card
3. View prices from multiple platforms
4. Click **Book** to visit the booking platform

### Exploring Destinations

1. Navigate to **Destinations** from the menu
2. Use filters to find destinations matching your preferences
3. Click on a destination to start planning a trip

---

## 🏗️ Project Structure

```
ai-trip-planner/
├── public/
│   └── vite.svg              # Favicon
├── src/
│   ├── account/              # Account settings page
│   │   └── index.jsx
│   ├── auth/                 # Authentication pages
│   │   ├── Login.jsx
│   │   └── Signup.jsx
│   ├── components/
│   │   ├── BookingComparison.jsx  # Price comparison component
│   │   ├── Layout.jsx         # Main layout wrapper
│   │   ├── custom/
│   │   │   ├── Footer.jsx
│   │   │   ├── Header.jsx
│   │   │   └── Hero.jsx
│   │   └── ui/               # Reusable UI components
│   │       ├── button.jsx
│   │       ├── dialog.jsx
│   │       ├── input.jsx
│   │       ├── popover.jsx
│   │       ├── toast.jsx
│   │       └── toaster.jsx
│   ├── constant/
│   │   └── option.jsx        # Form options
│   ├── create-trip/          # Trip creation page
│   │   └── index.jsx
│   ├── destinations/         # Destinations explorer
│   │   └── index.jsx
│   ├── hooks/
│   │   └── use-toast.js     # Toast notification hook
│   ├── lib/
│   │   └── utils.js          # Utility functions
│   ├── my-trip/             # User trips page
│   │   ├── componets/
│   │   │   └── Usertripcard.jsx
│   │   └── index.jsx
│   ├── service/             # API services
│   │   ├── AImodal.jsx      # Gemini AI integration
│   │   ├── database.js      # Supabase database functions
│   │   ├── Globalapi.jsx    # Global API utilities
│   │   └── supabaseconfig.jsx
│   ├── View-trip/           # Trip detail view
│   │   ├── [trip-id]/
│   │   │   └── index.jsx
│   │   └── components/
│   │       ├── Hotels.jsx
│   │       ├── Iformation.jsx
│   │       └── PlacetoVists.jsx
│   ├── App.jsx              # Main app component
│   ├── App.css              # Global styles
│   ├── index.css            # Tailwind CSS imports
│   └── main.jsx             # Application entry point
├── .env                     # Environment variables (create this)
├── .gitignore
├── components.json          # shadcn/ui configuration
├── eslint.config.js
├── index.html
├── jsconfig.json
├── package.json
├── postcss.config.js
├── tailwind.config.js
└── vite.config.js
```

---

## 🛠️ Tech Stack

### Frontend
- **React 18.3** - UI library
- **Vite 5.4** - Build tool and dev server
- **React Router 6.28** - Client-side routing
- **Tailwind CSS 3.4** - Utility-first CSS framework
- **Lucide React** - Icon library
- **Radix UI** - Accessible component primitives

### Backend & APIs
- **Supabase** - PostgreSQL database and backend
- **Google Gemini AI** - AI-powered trip planning
- **Google OAuth 2.0** - User authentication
- **Geoapify** - Place autocomplete and geocoding
- **Pexels API** - Dynamic image fetching

### Development Tools
- **ESLint** - Code linting
- **PostCSS** - CSS processing
- **Autoprefixer** - CSS vendor prefixing

---

## 🔌 API Integrations

### Google Gemini AI
- **Purpose**: Generate personalized trip itineraries and recommendations
- **Models Used**: `gemini-1.5-flash`, `gemini-pro`
- **Rate Limits**: Based on your Google Cloud quota

### Supabase
- **Purpose**: Store user trips and trip data
- **Database**: PostgreSQL
- **Features**: Real-time subscriptions, row-level security

### Google OAuth
- **Purpose**: User authentication
- **Flow**: Authorization code flow
- **Scopes**: Email, profile

### Geoapify
- **Purpose**: Place autocomplete and location search
- **Features**: Address autocomplete, geocoding

### Pexels API
- **Purpose**: Fetch destination and hotel images
- **Usage**: Dynamic image loading for better UX

---

## 🎯 Available Scripts

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run ESLint
npm run lint
```

---

## 🌐 Routes

| Route | Description |
|-------|-------------|
| `/` | Homepage with hero section |
| `/create-trip` | Create a new trip plan |
| `/my-trip` | View all saved trips |
| `/view-trip/:tripId` | View detailed trip information |
| `/destinations` | Browse and filter destinations |
| `/account` | Account settings and profile |
| `/auth/login` | Login page |
| `/auth/signup` | Signup page |

---

## 🔒 Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `VITE_GEMINI_API_KEY` | Google Gemini AI API key | ✅ Yes |
| `VITE_SUPABASE_URL` | Supabase project URL | ✅ Yes |
| `VITE_SUPABASE_ANON_KEY` | Supabase anonymous key | ✅ Yes |
| `VITE_GOOGLE_AUTH_CLIENT_ID` | Google OAuth Client ID | ✅ Yes |
| `VITE_GEOAPIFY_API_KEY` | Geoapify API key | ⚠️ Optional |

---

## 🐛 Troubleshooting

### API Key Issues
- Ensure all API keys are correctly set in `.env`
- Restart the dev server after changing `.env` variables
- Check API key restrictions in Google Cloud Console

### Database Errors
- Verify Supabase table schema matches the expected structure
- Check that `userEmail` column exists (case-sensitive)
- Ensure Supabase project is active

### OAuth Redirect Errors
- Verify redirect URI matches exactly in Google Cloud Console
- Check that redirect URI includes the correct port (5173 for dev)

### Build Errors
- Clear `node_modules` and reinstall: `rm -rf node_modules && npm install`
- Check Node.js version compatibility
- Verify all dependencies are installed

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🙏 Acknowledgments

- [Google Gemini AI](https://ai.google.dev/) for powerful AI capabilities
- [Supabase](https://supabase.com/) for backend infrastructure
- [Tailwind CSS](https://tailwindcss.com/) for beautiful styling
- [Radix UI](https://www.radix-ui.com/) for accessible components
- [Lucide](https://lucide.dev/) for beautiful icons

---

## 📧 Support

For support, email your-email@example.com or open an issue in the repository.

---

<div align="center">

**Made with ❤️ using React and AI**

⭐ Star this repo if you find it helpful!

</div>
#   a i - t r i p - p l a n n e r  
 