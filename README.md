# Ryuzeei - Tweet Application

A Django-based social media application that allows users to share tweets, manage profiles, and interact with a community. Similar to Twitter, it provides a clean interface for posting, editing, and deleting tweets with optional photo attachments.

## Features

### User Management
- **User Registration**: Create new user accounts with username, email, and password
- **User Authentication**: Secure login and logout functionality
- **User Profiles**: View and edit user profile information (first name, last name, email)
- **Profile Dashboard**: View all tweets posted by a user

### Tweet Management
- **Create Tweets**: Post new tweets with up to 240 characters and optional photo attachments
- **Edit Tweets**: Modify existing tweets (only by the tweet owner)
- **Delete Tweets**: Remove tweets with confirmation (only by the tweet owner)
- **Tweet Feed**: Browse all tweets from all users, organized by creation date (newest first)
- **Photo Support**: Upload and display photos with tweets

### Security
- **Login Required**: Most features require user authentication
- **User-Specific Access**: Users can only edit or delete their own tweets
- **Session Management**: Secure session handling with logout functionality

## Tech Stack

- **Backend Framework**: Django 6.0.3
- **Database**: SQLite (db.sqlite3)
- **Image Processing**: Pillow 12.1.1
- **Python Version**: 3.x
- **Other Dependencies**: asgiref, sqlparse, tzdata

## Installation

### Prerequisites
- Python 3.x
- pip (Python package manager)

### Setup Instructions

1. **Clone or navigate to the project directory**
   ```bash
   cd ryuzeei
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv .venv
   ```

3. **Activate the virtual environment**
   - On Windows:
     ```bash
     .venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source .venv/bin/activate
     ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

5. **Apply migrations**
   ```bash
   python manage.py migrate
   ```

6. **Create a superuser** (optional, for admin access)
   ```bash
   python manage.py createsuperuser
   ```

7. **Run the development server**
   ```bash
   python manage.py runserver
   ```

   The application will be available at `http://127.0.0.1:8000/`

## Usage

### Home Page
- Visit `/` to view the home page with application information

### Tweet Feed
- Visit `/` (or `/tweet/`) to see all tweets from all users

### Create a Tweet
1. Log in to your account
2. Navigate to `/tweet/create/`
3. Enter your tweet (max 240 characters)
4. Optionally upload a photo
5. Click submit to post

### Edit a Tweet
1. Log in to your account
2. Navigate to a tweet you own
3. Go to `/tweet/<tweet_id>/edit/`
4. Modify the content or photo
5. Submit to save changes

### Delete a Tweet
1. Go to `/tweet/<tweet_id>/delete/`
2. Confirm deletion on the confirmation page
3. Tweet will be removed from the feed

### User Profile
- Visit `/tweet/profile/` to view your profile and all your tweets
- Visit `/tweet/profile/edit/` to edit your profile information

### Registration
- Visit `/tweet/register/` to create a new account
- Provide username, email, and password

### Login/Logout
- Use Django's built-in authentication system
- Login via `/accounts/login/`
- Logout via `/accounts/logout/`

## Project Structure

```
ryuzeei/
├── manage.py              # Django management script
├── db.sqlite3             # SQLite database
├── requirements.txt       # Python dependencies
├── media/                 # User-uploaded media files
│   └── photos/           # Tweet photo uploads
├── ryuzeei/              # Main project configuration
│   ├── settings.py       # Django settings
│   ├── urls.py           # Main URL routing
│   ├── asgi.py           # ASGI configuration
│   └── wsgi.py           # WSGI configuration
├── tweet/                # Tweet app
│   ├── models.py         # Tweet and User models
│   ├── forms.py          # Tweet and Registration forms
│   ├── views.py          # Application views and logic
│   ├── urls.py           # App URL routing
│   ├── admin.py          # Django admin configuration
│   ├── migrations/       # Database migrations
│   └── templates/        # HTML templates
│       ├── tweet_list.html       # Tweet feed
│       ├── tweet_form.html       # Create/edit tweet form
│       ├── tweet_confirm_delete.html  # Delete confirmation
│       └── index.html            # Home page
└── templates/            # Global templates
    ├── layout.html           # Base template
    ├── accounts/             # Account templates
    │   ├── profile.html      # User profile view
    │   └── profile_edit.html # Profile editing
    └── registration/         # Registration templates
        ├── login.html        # Login page
        ├── register.html     # Registration form
        └── logged_out.html   # Logout confirmation
```

## Models

### Tweet Model
- **user**: Foreign key to Django User model (CASCADE on delete)
- **text**: Text content (max 240 characters)
- **photo**: Optional image field (stored in media/photos/)
- **created_at**: Timestamp of tweet creation (auto-set)
- **updated_at**: Timestamp of last update (auto-updated)

### User Model
- Uses Django's built-in User model
- Fields: username, email, first_name, last_name, password

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Home page |
| `/tweet/` | GET | Tweet feed (all tweets) |
| `/tweet/create/` | GET, POST | Create new tweet |
| `/tweet/<id>/edit/` | GET, POST | Edit tweet |
| `/tweet/<id>/delete/` | GET, POST | Delete tweet |
| `/tweet/register/` | GET, POST | User registration |
| `/tweet/profile/` | GET | View user profile |
| `/tweet/profile/edit/` | GET, POST | Edit profile |
| `/tweet/accounts/` | GET | Accounts page |
| `/accounts/login/` | GET, POST | User login |
| `/accounts/logout/` | POST | User logout |

## Future Enhancements

Some potential features for future development:
- Like/favorite functionality
- Comment/reply system
- Follow/unfollow users
- Search functionality
- Retweet functionality
- Direct messaging
- Trending topics
- Tweet notifications
- User suggestions

## Requirements

See `requirements.txt` for all dependencies:
- Django 6.0.3
- Pillow 12.1.1 (image processing)
- asgiref 3.11.1
- sqlparse 0.5.5
- tzdata 2025.3

## Development Notes

- The database uses SQLite, suitable for development. For production, consider PostgreSQL or MySQL.
- Media files are stored in the `media/photos/` directory.
- The application uses Django's built-in authentication and session management.
- All views that modify data require login authentication using `@login_required` decorator.

## License

This project is open source and available for educational purposes.

---

**Built with Django** | **Python Social Media Application**
