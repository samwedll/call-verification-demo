# Call Verification System

A comprehensive call verification system with executive management, security alerts, and analytics dashboard.

## Features

### 🔐 Security & Verification
- **Multiple Verification Modes**: Simple passphrase and challenge-response
- **Security Lockout**: Automatic lockout after failed attempts
- **Real-time Alerts**: Email and SMS notifications for security events
- **Executive Management**: Secure executive database with alias support

### 📊 Analytics & Reporting
- **Executive Analytics**: Individual performance tracking
- **Security Monitoring**: Failed attempts and lockout tracking
- **Trend Analysis**: Daily, weekly, and monthly reports
- **Department Statistics**: Performance by department

### 🚨 Alert System
- **Email Alerts**: SendGrid integration with HTML templates
- **SMS Alerts**: Textbelt integration for critical notifications
- **Configurable Alerts**: Customizable alert types and frequency
- **Compliance Ready**: TCPA-compliant consent forms

### 👥 Executive Management
- **Executive Database**: Secure storage with role-based access
- **Alias Security**: Optional alias/handle system for enhanced security
- **Bulk Operations**: CSV import/export for executive management
- **Verification History**: Complete audit trail for each executive

## Tech Stack

### Backend
- **Node.js** with Express.js
- **PostgreSQL** database
- **JWT** authentication
- **bcryptjs** password hashing
- **SendGrid** & **Textbelt** for notifications

### Frontend
- **React** with TypeScript
- **Vite** build tool
- **Bootstrap** UI framework
- **React Router** for navigation

## Quick Start

### Prerequisites
- Node.js 18+
- PostgreSQL 12+
- Git

### Local Development

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd call-verification
   ```

2. **Backend Setup**
   ```bash
   cd call-verification-api
   npm install
   cp .env.example .env
   # Configure your .env file with database credentials
   npm run dev
   ```

3. **Frontend Setup**
   ```bash
   cd call-verification-frontend
   npm install
   npm run dev
   ```

4. **Database Setup**
   ```bash
   # Create database
   createdb call_verification_db
   
   # Run migrations
   psql call_verification_db < migrations/initial-schema.sql
   psql call_verification_db < migrations/executive-management.sql
   psql call_verification_db < migrations/admin-alert-settings.sql
   ```

### Environment Variables

Create a `.env` file in the `call-verification-api` directory:

```env
# Database Configuration
DB_USER=your_username
DB_HOST=localhost
DB_NAME=call_verification_db
DB_PASSWORD=your_password
DB_PORT=5432

# Server Configuration
PORT=4000
NODE_ENV=development

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-change-in-production

# Email Configuration (SendGrid)
SENDGRID_API_KEY=your_sendgrid_api_key
SENDGRID_FROM_EMAIL=alerts@yourdomain.com

# SMS Configuration (Textbelt)
TEXTBELT_API_KEY=your_textbelt_api_key
TEXTBELT_API_TEST_KEY=your_textbelt_test_key
```

## Deployment

### Railway Deployment

1. **Connect to Railway**
   - Install Railway CLI: `npm install -g @railway/cli`
   - Login: `railway login`
   - Link project: `railway link`

2. **Deploy Backend**
   ```bash
   cd call-verification-api
   railway up
   ```

3. **Deploy Frontend**
   ```bash
   cd call-verification-frontend
   railway up
   ```

4. **Configure Environment Variables**
   - Set all environment variables in Railway dashboard
   - Configure PostgreSQL database
   - Set up SendGrid and Textbelt credentials

### Production Considerations

- **Database**: Use Railway PostgreSQL addon
- **Environment**: Set `NODE_ENV=production`
- **Security**: Use strong JWT secrets
- **Monitoring**: Enable Railway monitoring
- **Backups**: Configure database backups

## API Documentation

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration

### Verifications
- `POST /api/verifications` - Create verification
- `GET /api/verifications/:id/status` - Get verification status
- `POST /api/verifications/:id/confirm` - Confirm verification

### Executives
- `GET /api/executives` - List executives
- `POST /api/executives` - Create executive
- `PUT /api/executives/:id` - Update executive
- `DELETE /api/executives/:id` - Delete executive

### Analytics
- `GET /api/analytics/overview` - System overview
- `GET /api/analytics/trends` - Verification trends
- `GET /api/analytics/security-events` - Security incidents

## Security Features

### Authentication
- JWT-based authentication
- Role-based access control (Manager/Employee)
- Password hashing with bcryptjs

### Verification Security
- Rate limiting on API endpoints
- Security lockout after failed attempts
- Real-time security monitoring
- Audit logging for all actions

### Alert System
- Email alerts via SendGrid
- SMS alerts via Textbelt
- Configurable alert types
- TCPA-compliant consent forms

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation

## Changelog

### v1.0.0
- Initial release with core verification functionality
- Executive management system
- Analytics dashboard
- Alert system with email and SMS
- Security features and compliance
