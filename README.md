# 🐦 Twitter Clone

A full-featured Twitter clone built with PHP and MySQL. Post tweets, interact with users, and experience all the core features of a social media platform.

## What's Included

- User authentication & profiles
- Post tweets with text and images
- Retweet and quote tweets
- Like and comment on tweets (nested comments)
- Follow/unfollow users
- Real-time notifications
- Mention users with @ and hashtags
- Search users by name/username
- Edit profile (avatar, cover, bio)
- Account settings (username, email, password)
- Tweet editing
- Voice messaging

## Tech Stack

**Frontend**: HTML5, CSS3, JavaScript, jQuery, Bootstrap, AJAX  
**Backend**: PHP 7.4 (OOP)  
**Database**: MySQL 8.0  
**Containerization**: Docker & Docker Compose

## How to Run

**Prerequisites**: Docker & Docker Compose

```bash
# Navigate to project folder
cd twitter-clone-master

# Start with Docker
docker-compose up -d
```

## Access Points

- **Application**: http://localhost:8000
- **Database**: localhost:3307

## Key Features

- **Social Interaction**: Post, retweet, quote, like, comment with nested replies
- **User Management**: Follow/unfollow, search users, edit profiles
- **Rich Content**: Image uploads, voice messages, tweet editing
- **Engagement**: Mentions, hashtags, notifications
- **Customization**: Change avatar, cover photo, bio, account settings

## Docker Commands

```bash
# Start application
docker-compose up -d

# Stop application
docker-compose down

# View logs
docker-compose logs -f

# Restart after changes
docker-compose restart
```

---

Built with PHP & MySQL
