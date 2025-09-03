# MyDay - Production Ready Payroll & Attendance Tracking App

A comprehensive React Native application built with Expo for managing employee attendance, payroll, leave requests, and expenses. Designed for small to medium-sized businesses with robust features for both employees and administrators.

## 🚀 Features

### For Employees
- **Attendance Tracking**
  - GPS-based punch in/out
  - Real-time location verification
  - Attendance history and analytics
  - Monthly attendance reports
  - Late arrival and overtime tracking

- **Payroll Management**
  - Detailed salary breakdowns
  - Tax calculations (Indian tax slabs)
  - Payslip generation and download
  - Year-to-date earnings tracking
  - Overtime and bonus calculations

- **Leave Management**
  - Submit leave requests (sick, vacation, personal, emergency)
  - Track leave balance and usage
  - Calendar view of approved leaves
  - Leave history and reports

- **Expense Management**
  - Submit expense reports with receipts
  - Category-wise expense tracking
  - Budget monitoring and limits
  - Expense approval workflow

### For Administrators
- **Employee Management**
  - Add, update, and manage employees
  - Role-based access control
  - Department and team organization
  - Employee status tracking

- **Attendance Analytics**
  - Real-time attendance dashboard
  - Department-wise attendance rates
  - Attendance reports and exports
  - Late arrival and absence tracking

- **Payroll Processing**
  - Batch payroll generation
  - Salary structure management
  - Tax and deduction calculations
  - Payroll reports and compliance

- **Approval Workflows**
  - Leave request approvals
  - Expense report approvals
  - Multi-level approval support
  - Notification system

## 🛠 Tech Stack

- **Frontend**: React Native with Expo
- **Backend**: Supabase (PostgreSQL, Auth, Storage)
- **Navigation**: Expo Router
- **UI Components**: Custom components with Lucide icons
- **State Management**: React Hooks and Context
- **Authentication**: Supabase Auth
- **Database**: PostgreSQL with Row Level Security

## 📋 Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Expo CLI
- Supabase account
- iOS Simulator or Android Emulator (for development)

## 🔧 Installation & Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd myday-app
npm install
```

### 2. Supabase Setup

#### Create a New Supabase Project
1. Go to [supabase.com](https://supabase.com)
2. Create a new project
3. Copy your project URL and anon key

#### Set Up Environment Variables
```bash
cp .env.example .env
```

Edit `.env` with your Supabase credentials:
```env
EXPO_PUBLIC_SUPABASE_URL=your_supabase_project_url
EXPO_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
EXPO_PUBLIC_APP_ENV=development
```

#### Run Database Migrations
Execute the SQL files in `supabase/migrations/` in order:

1. `20250723051131_smooth_wind.sql` - Employee tables
2. `20250723051145_divine_portal.sql` - Attendance tables
3. `20250723051150_odd_credit.sql` - Expense tables
4. `20250723051157_dark_frog.sql` - Leave request tables

### 3. Start Development Server
```bash
npm run dev
```

## 🏗 Database Schema

### Tables

#### `employees`
- Employee information and profiles
- Role-based access (admin, manager, employee)
- Department and contact details

#### `attendance`
- Daily punch in/out records
- GPS location tracking
- Status (present, absent, late, half-day)
- Total hours calculation

#### `leave_requests`
- Leave applications and approvals
- Leave types and duration
- Approval workflow

#### `expenses`
- Expense reports and receipts
- Category-wise tracking
- Approval status

## 🔐 Authentication & Security

- **Row Level Security (RLS)** enabled on all tables
- **JWT-based authentication** with Supabase Auth
- **Role-based access control** (Admin, Manager, Employee)
- **Data isolation** per organization/company

### Default Credentials
```
Admin User:
Email: admin@progenicslabs.com
Password: password123

Employee User:
Email: priya@progenicslabs.com
Password: password123
```

## 📱 App Structure

```
app/
├── (tabs)/
│   ├── index.tsx           # Dashboard
│   ├── attendance.tsx      # Attendance tracking
│   ├── payroll.tsx         # Payroll & salary
│   ├── profile.tsx         # User profile
│   └── admin.tsx           # Admin panel
├── login.tsx               # Authentication
└── _layout.tsx             # Root layout

components/
├── Header.tsx              # App header
├── StatsCard.tsx           # Statistics display
├── AttendanceCard.tsx      # Attendance widget
├── PayslipCard.tsx         # Payslip component
├── LeaveRequestForm.tsx    # Leave form
├── ExpenseForm.tsx         # Expense form
└── ...

hooks/
├── useAuth.tsx             # Authentication logic
├── useAttendance.ts        # Attendance management
├── usePayroll.ts           # Payroll calculations
├── useLeaveRequests.ts     # Leave management
├── useExpenses.ts          # Expense tracking
└── useAdmin.ts             # Admin functions

lib/
└── supabase.ts             # Database configuration
```

## 💼 Business Logic

### Attendance System
- **Working Hours**: 8 hours/day, ~22 days/month
- **Late Policy**: After 9:30 AM marked as late
- **GPS Verification**: Location-based attendance
- **Overtime**: 1.5x hourly rate for extra hours

### Payroll Calculations
- **Indian Tax Slabs**: FY 2024-25 new regime
- **Deductions**: PF (12%), ESI (0.75%), Professional Tax
- **Components**: Basic, HRA (40%), Allowances, Medical, Conveyance
- **Compliance**: IT Act, Minimum Wages Act

### Leave Policy
- **Annual Entitlement**: 
  - Sick Leave: 12 days
  - Vacation: 21 days
  - Personal: 5 days
  - Emergency: 3 days
- **Carry Forward**: Up to 5 days
- **Approval**: Manager/Admin approval required

### Expense Management
- **Daily Limit**: ₹5,000
- **Monthly Budget**: ₹50,000
- **Categories**: Travel, Meals, Supplies, Training, etc.
- **Receipt Policy**: Required for amounts > ₹500

## 🚀 Deployment

### Build for Production

#### iOS
```bash
eas build --platform ios
```

#### Android
```bash
eas build --platform android
```

#### Web
```bash
npm run build:web
```

### Environment Configuration

For production deployment, update environment variables:

```env
EXPO_PUBLIC_SUPABASE_URL=your_production_supabase_url
EXPO_PUBLIC_SUPABASE_ANON_KEY=your_production_anon_key
EXPO_PUBLIC_APP_ENV=production
```

### Production Checklist

- [ ] Set up production Supabase project
- [ ] Configure Row Level Security policies
- [ ] Set up proper backup strategy
- [ ] Configure monitoring and logging
- [ ] Set up SSL certificates
- [ ] Test all user roles and permissions
- [ ] Validate payroll calculations
- [ ] Test attendance GPS accuracy
- [ ] Verify expense approval workflows

## 🔧 Configuration

### Customization Options

#### Company Settings
- Modify working hours in `useAttendance.ts`
- Update leave policies in `useLeaveRequests.ts`
- Adjust expense limits in `useExpenses.ts`
- Change tax calculations in `usePayroll.ts`

#### Branding
- Update app name in `app.json`
- Replace icons in `assets/`
- Modify color scheme in component styles
- Update company information in login screen

## 📊 Analytics & Reporting

### Available Reports
- **Attendance Reports**: Daily, monthly, yearly
- **Payroll Reports**: Department-wise, period-wise
- **Leave Reports**: Balance, usage, trends
- **Expense Reports**: Category-wise, budget analysis

### Export Options
- CSV format for all reports
- Date range filtering
- Department/employee filtering
- Status-based filtering

## 🔍 Troubleshooting

### Common Issues

#### App Not Starting
- Check Node.js version (16+)
- Verify environment variables
- Clear npm cache: `npm start -- --clear`

#### Database Connection Issues
- Verify Supabase credentials
- Check network connectivity
- Ensure RLS policies are set correctly

#### Authentication Problems
- Clear app data and try again
- Check user exists in employees table
- Verify password requirements

#### GPS/Location Issues
- Enable location permissions
- Test on physical device
- Check location accuracy settings

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Commit changes: `git commit -am 'Add new feature'`
4. Push to branch: `git push origin feature/new-feature`
5. Submit a pull request

### Development Guidelines
- Follow TypeScript best practices
- Write meaningful commit messages
- Add error handling for all async operations
- Update documentation for new features
- Test on both iOS and Android

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For support and questions:
- Email: support@progenicslabs.com
- Documentation: Check the `/docs` folder
- Issues: Use GitHub Issues for bug reports

## 🚧 Roadmap

### Upcoming Features
- [ ] Push notifications
- [ ] Biometric authentication
- [ ] Advanced analytics dashboard
- [ ] Integration with accounting software
- [ ] Mobile app for managers
- [ ] Shift scheduling
- [ ] Performance tracking
- [ ] Document management
- [ ] Chat/messaging system
- [ ] Multi-company support

### Version History
- **v1.0.0**: Initial release with core features
- **v1.1.0**: Enhanced payroll calculations
- **v1.2.0**: Advanced reporting features
- **v1.3.0**: Mobile optimizations

---

**Built with ❤️ by Progenics Labs**
#   m y d a y - m a i n  
 