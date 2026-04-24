# 🏥 Evercare - Elderly Assistance Platform

**Evercare** is a community-driven platform that empowers elderly people to request assistance with daily tasks while providing income opportunities for helpers. Elderly users (seniors) can post jobs they need help with, and trained helpers can accept these jobs on a paid basis, creating a safe and trusted service delivery ecosystem.

> *Connecting compassionate helpers with elderly individuals who need support*

---

## 📖 Project Overview

Evercare bridges the gap between elderly people who need assistance and individuals willing to provide care services for compensation. The platform emphasizes safety, reliability, and ease of use through:

- **For Elderly Users**: Easy job posting, helper verification, real-time tracking, emergency SOS, and community support
- **For Helpers**: Income opportunities, flexible scheduling, reputation building through ratings, and transparent payments
- **For Admin**: Platform management, user verification, dispute resolution, and analytics

### Key Value Propositions
- **Safety First**: Aadhaar verification for helpers, phone verification, emergency contact system
- **Transparency**: Ratings, feedback, and job history for all users
- **Flexibility**: Job-based earning for helpers, customizable assistance requests for elderly
- **Trust**: Community ratings, profile verification, secure payment handling

---

## 🌟 Core Features

### 👴 Elderly Dashboard Features
- **Create Assistance Requests**: Post jobs with location, time, description, and compensation
- **Browse Helpers**: View verified helpers, ratings, and reviews before accepting assistance
- **Real-time Tracking**: Track helper location during active jobs via GPS
- **Manage Jobs**: Monitor job status from posting to completion
- **Emergency SOS**: One-click emergency alert system that notifies helpers and emergency contacts
- **Job History**: View all completed jobs with details and ratings
- **Contact Management**: Maintain trusted contacts for emergencies
- **Feedback & Ratings**: Rate helpers and provide detailed feedback after job completion
- **Profile Editing**: Update personal information and emergency contacts

### 💼 Helper Dashboard Features
- **Browse Jobs**: Discover available assistance requests near your location
- **Accept Jobs**: View job details and accept suitable assignments
- **Active Job Tracking**: Monitor job progress and communicate with elderly user
- **Location Sharing**: Share real-time GPS location while traveling and during work
- **Earnings**: Track accepted jobs and completed work
- **Reputation Building**: Receive ratings and feedback from elderly users
- **Job History**: Complete record of all completed assistance requests
- **Profile Verification**: Complete Aadhaar verification for trusted status
- **Feedback System**: Provide feedback on job experiences

### ⚙️ Admin Dashboard Features
- **User Management**: Monitor and manage all users on the platform
- **Job Oversight**: Track all job postings and completions
- **Verification Status**: Manage user verification and eligibility
- **Dispute Resolution**: Handle complaints and resolve conflicts
- **Platform Analytics**: View statistics and platform health metrics

---

## 🎯 User Workflow

### Elderly User Journey
1. Sign up with Google OAuth + Phone verification
2. Complete profile (personal details, location, emergency contacts)
3. Create an assistance job (task description, location, budget, urgency)
4. Browse available helpers and their ratings
5. Helper accepts the job
6. Real-time track helper's arrival and work progress
7. Complete the job and provide feedback/rating
8. Secure payment confirmation

### Helper User Journey
1. Sign up with Google OAuth + Phone verification
2. Complete profile with Aadhaar verification
3. Browse available jobs in their area
4. Accept a suitable job
5. Travel to elderly person's location (location shared in real-time)
6. Complete the assigned task
7. Confirm job completion
8. Receive payment
9. Get rated and provide feedback

---

## 🚀 Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React 18.3, Vite, Tailwind CSS, React Router 7 |
| **Backend** | Supabase (PostgreSQL Database) |
| **Authentication** | Supabase Auth with Google OAuth |
| **Maps & Location** | Google Maps API with Real-time Tracking |
| **Email Service** | Resend API for Notifications & SOS Alerts |
| **Deployment** | Vercel (Frontend) |
| **Build Tools** | Vite, ESLint, PostCSS, Autoprefixer |

---

## 📦 Project Structure

```
evercare/
├── src/
│   ├── components/              # Reusable UI components
│   │   ├── AcceptJobs.jsx       # Helper job browsing
│   │   ├── CreateJob.jsx        # Elderly job posting
│   │   ├── JobWorkflow.jsx      # Job progress management
│   │   ├── HelperLocationTracker.jsx  # GPS tracking
│   │   ├── SOS.jsx              # Emergency alert system
│   │   ├── Contacts.jsx         # Emergency contacts
│   │   ├── Feedback.jsx         # Job feedback/ratings
│   │   ├── EditProfile.jsx      # Profile management
│   │   ├── AbortedJobs.jsx      # Cancelled/aborted jobs
│   │   ├── JobHistory.jsx       # Historical records
│   │   └── CustomSidebar.jsx    # Navigation sidebar
│   ├── pages/
│   │   ├── MainMenu.jsx         # Dashboard home
│   │   ├── CreateJob.jsx        # Job creation page
│   │   └── JobHistory.jsx       # History page
│   ├── App.jsx                  # Main routing & auth
│   ├── Login.jsx                # Login interface
│   ├── VerifyPhone.jsx          # Phone verification
│   ├── CompleteProfile.jsx      # Profile completion
│   ├── ElderlyDashboard.jsx     # Elderly main interface
│   ├── HelperDashboard.jsx      # Helper main interface
│   ├── AdminDashboard.jsx       # Admin controls
│   ├── supabaseClient.js        # Supabase config
│   └── App.css / index.css      # Global styling
├── api/
│   └── send-sos-email.js        # SOS email handler
├── supabase/
│   ├── config.toml              # Supabase config
│   └── functions/
│       └── send-sos-email/      # Serverless email function
├── complete_database_setup.sql  # Complete DB schema
├── vite.config.js               # Vite configuration
├── tailwind.config.js           # Tailwind CSS config
├── postcss.config.js            # PostCSS config
└── package.json                 # Dependencies & scripts
```

---

## 📋 Prerequisites

- **Node.js** 18 or higher
- **npm** or **yarn** package manager
- **Supabase Account** (for database and auth)
- **Google Cloud Account** (for Maps API and OAuth)
- **Resend Account** (for email notifications)
- **Git** for version control

---

## 🛠️ Local Development Setup

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/evercare.git
cd evercare
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Environment Configuration
Create a `.env.local` file in the root directory:
```bash
# Supabase Configuration
VITE_SUPABASE_URL=https://your-supabase-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key

# Google Maps API
VITE_GOOGLE_MAPS_API_KEY=your-google-maps-api-key

# Resend Email Service
VITE_RESEND_API_KEY=your-resend-api-key
```

**How to get these keys:**

- **Supabase**: Create project at [supabase.com](https://supabase.com) → Project Settings → API
- **Google Maps**: Enable Maps & Places API in [Google Cloud Console](https://console.cloud.google.com)
- **Resend**: Sign up at [resend.com](https://resend.com) → Get API Key from settings

### 4. Database Setup
### 4. Database Setup

Navigate to your Supabase project dashboard:
1. Go to **SQL Editor** → **New Query**
2. Copy the contents of `complete_database_setup.sql`
3. Paste and execute the entire script
4. This creates all necessary tables, policies, and functions

The setup includes:
- `profiles` - User information with verification status
- `jobs` - Assistance requests and job details
- `job_history` - Completed job records
- `ratings` - User ratings and feedback
- `sos_alerts` - Emergency alert history
- `contacts` - Emergency contact management

### 5. Start Development Server

```bash
npm run dev
```

The application will be available at `http://localhost:5173`

### Development Commands

```bash
npm run dev          # Start development server with hot reload
npm run build        # Build for production
npm run preview      # Preview production build locally
npm run lint         # Run ESLint code quality checks
```

---

## 🔐 Authentication Flow

1. **Google OAuth Login** - User signs in with Google account
2. **Phone Verification** - OTP sent to verify phone number
3. **Profile Completion** - User completes profile information
4. **Role Selection** - Choose between Elderly or Helper role
5. **Verification** (Helpers only) - Aadhaar document verification
6. **Dashboard Access** - Access role-specific dashboard

---

## 🔒 Security Features

- **Row Level Security (RLS)**: All database tables have RLS policies
- **Aadhaar Verification**: Helpers must verify identity with Aadhaar
- **Phone Verification**: OTP-based phone number validation
- **OAuth Authentication**: Secure Google OAuth integration
- **Secure File Storage**: Encrypted storage for sensitive documents
- **Payment Safety**: Confirmation required from both parties
- **Emergency Verification**: Trusted contacts system for emergencies

---

## 📊 Database Schema Overview

### Profiles Table
```
- id (UUID, primary key)
- email
- phone
- full_name
- age
- current_location (GPS coordinates)
- user_role ('elderly' or 'helper')
- average_rating, total_ratings
- aadhaar_verified, aadhaar_number
- phone_verified
- profile_completed
```

### Jobs Table
```
- id (UUID)
- elderly_id, helper_id
- status ('pending', 'accepted', 'helper_on_way', 'helper_arrived', 'in_progress', 'payment_pending', 'completed', 'aborted')
- urgency ('low', 'medium', 'high', 'urgent')
- description, location
- budget, payment_confirmed_by_both
- job_started_at, job_ended_at, helper_arrived_at
```

### Ratings Table
```
- id (UUID)
- job_id, rater_id, ratee_id
- rating (1-5), comment
- created_at
```

---

## 🌐 Deployment to Vercel

### Quick Deploy with Vercel Button
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new?repository-url=https://github.com/yourusername/evercare)

### Manual Deployment Steps

#### Step 1: Prepare Repository
```bash
git add .
git commit -m "Ready for production deployment"
git push origin main
```

#### Step 2: Create Vercel Project
1. Visit [vercel.com](https://vercel.com) and sign in
2. Click **"Add New..." → "Project"**
3. Select **"Import Git Repository"** and choose your repository
4. Vercel automatically detects Vite configuration

#### Step 3: Configure Build Settings
In Vercel dashboard, set:
- **Framework Preset**: Vite
- **Build Command**: `npm run build`
- **Output Directory**: `dist`
- **Install Command**: `npm install`

#### Step 4: Add Environment Variables
In Vercel dashboard → **Settings → Environment Variables**, add:
```
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
VITE_GOOGLE_MAPS_API_KEY=your-maps-key
VITE_RESEND_API_KEY=your-resend-key
```

#### Step 5: Configure Supabase for Production
In Supabase dashboard → **Authentication → URL Configuration**:
- **Site URL**: `https://your-app.vercel.app`
- **Redirect URLs**: `https://your-app.vercel.app/`

#### Step 6: Deploy
Click **Deploy** button in Vercel dashboard

---

## 🔧 Environment Variables Reference

| Variable | Description | Example |
|----------|-------------|---------|
| `VITE_SUPABASE_URL` | Your Supabase project URL | `https://xxx.supabase.co` |
| `VITE_SUPABASE_ANON_KEY` | Supabase anonymous key | `eyJ...` |
| `VITE_GOOGLE_MAPS_API_KEY` | Google Maps API key | `AIzaSyD...` |
| `VITE_RESEND_API_KEY` | Resend email service key | `re_xxx...` |

---

## 🧪 Testing

### Manual Testing Checklist

#### Elderly User Testing
- [ ] Create account with Google OAuth
- [ ] Verify phone number
- [ ] Complete profile
- [ ] Create an assistance job
- [ ] View available helpers
- [ ] Track helper in real-time
- [ ] Complete job and provide rating

#### Helper User Testing
- [ ] Create account with Google OAuth
- [ ] Verify phone number
- [ ] Complete profile with Aadhaar
- [ ] Browse available jobs
- [ ] Accept a job
- [ ] Share location in real-time
- [ ] Complete job and receive rating

#### Emergency SOS Testing
- [ ] Trigger SOS alert
- [ ] Verify email notifications sent
- [ ] Check emergency contact list

---

## 🐛 Troubleshooting

### Common Issues

**"Database connection failed"**
- Verify Supabase URL and API key in `.env.local`
- Check Supabase project is active
- Ensure Row Level Security (RLS) policies are correct

**"Google OAuth not working"**
- Verify OAuth credentials in Google Cloud Console
- Check redirect URLs match your app URL
- Clear browser cookies and try again

**"Maps not displaying"**
- Verify Google Maps API key is valid
- Enable Maps JavaScript API in Google Cloud Console
- Check API key restrictions (if any)

**"Emails not sending"**
- Verify Resend API key is correct
- Check Resend domain verification
- Review Resend logs for delivery failures

**"Location tracking not working"**
- Request browser location permissions
- Check if HTTPS is enabled (required for GPS)
- Verify mobile device GPS is on

---

## 📈 Performance Optimization

- **Code Splitting**: Vite automatically handles code splitting
- **Image Optimization**: Optimize images before uploading
- **Database Queries**: Use Supabase select() to limit columns
- **Real-time Subscriptions**: Unsubscribe from unused channels

---

## 🎓 Learning Resources

- [React Documentation](https://react.dev)
- [Vite Guide](https://vitejs.dev)
- [Supabase Documentation](https://supabase.com/docs)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Google Maps Platform](https://developers.google.com/maps)

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork the Repository**
   ```bash
   git clone https://github.com/yourusername/evercare.git
   ```

2. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make Changes & Test**
   - Write clean, readable code
   - Follow ESLint rules
   - Test thoroughly

4. **Commit & Push**
   ```bash
   git add .
   git commit -m "Add: description of your changes"
   git push origin feature/your-feature-name
   ```

5. **Create Pull Request**
   - Describe your changes clearly
   - Link any related issues
   - Request review from maintainers

### Code Standards
- Use functional components with React hooks
- Follow camelCase naming conventions
- Add comments for complex logic
- Keep components focused and reusable
- Write meaningful commit messages

---

## 📄 License

This project is licensed under the **ISC License**. See the LICENSE file for details.

---

## 🆘 Support & Contact

- **Issues**: Report bugs via GitHub Issues
- **Discussions**: Start a GitHub Discussion for questions
- **Email**: contact@evercare.com
- **Documentation**: Check the [Wiki](https://github.com/yourusername/evercare/wiki)

---

## 📱 Mobile Optimization

Evercare is fully responsive and optimized for:
- Desktop browsers (Chrome, Firefox, Safari, Edge)
- Tablets (iPad, Android tablets)
- Mobile phones (iOS, Android)

---

## 🔮 Future Features & Roadmap

- [ ] Multi-language support
- [ ] Video call integration
- [ ] Subscription plans for frequent helpers
- [ ] AI-powered job matching
- [ ] Premium features for elderly users
- [ ] Mobile app (iOS & Android)
- [ ] Advanced analytics dashboard
- [ ] Integration with payment gateways

---

## 📞 Quick Links

- **Live Demo**: [https://evercare.vercel.app](https://evercare.vercel.app)
- **GitHub**: [github.com/yourusername/evercare](https://github.com/yourusername/evercare)
- **Issues**: [Report a bug](https://github.com/yourusername/evercare/issues)
- **Discussions**: [Ask a question](https://github.com/yourusername/evercare/discussions)

---

## ✨ Acknowledgments

- React and Vite communities for excellent tools
- Supabase for powerful backend infrastructure
- Google for Maps and OAuth services
- Resend for reliable email delivery
- Our contributors and users for feedback

---

**Last Updated**: April 2025
**Maintainers**: Evercare Development Team

Made with ❤️ for elderly care and community support
