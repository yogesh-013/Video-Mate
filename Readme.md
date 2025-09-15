# VideoMate - Full Stack Video Hosting Platform

## Overview
VideoMate is a comprehensive video hosting and micro-blogging platform, similar to YouTube and Twitter. It is built using **Node.js, Express.js, React.js, and MongoDB**, providing features like **user authentication, video uploading, commenting, liking/disliking, subscribing/unsubscribing, watch history, and an admin panel**. It follows security best practices with **JWT, bcrypt, access tokens, and refresh tokens**.

## Features

### User Management:
- Registration, login, logout, password management
- Profile customization (avatar, cover image, and other details)
- Watch history tracking and clearing
- Liked videos tracking

### Video Management:
- Video uploading
- Canceling video uploads with backend resource cleanup
- Visibility control (publish/unpublish)
- Video editing and deletion
- Video search and pagination

### Tweet Management:
- Creating and publishing tweets
- Viewing user tweets
- Updating and deleting tweets
- Liking and disliking tweets

### Subscription Management:
- Subscribing to channels
- Viewing channel subscribers
- Viewing subscribed channel lists

### Playlist Management:
- Creating, updating, and deleting playlists
- Adding and removing videos from playlists
- Viewing user playlists

### Like Management:
- Liking/unliking videos, comments, and tweets
- Viewing liked videos

### Comment Management:
- Adding, updating, and deleting comments on videos

### Dashboard:
- Viewing channel statistics (views, subscribers, videos, likes)
- Accessing uploaded videos and controls
- Viewing video statistics (status, name, upload date, views, comments, likes)

### Health Check:
- Endpoint to verify server status

## Technologies Used
- **Backend:** Node.js, Express.js, MongoDB, Mongoose
- **Frontend:** React.js, TailWind CSS, Redux, Toaster
- **Security:** JWT for authentication, bcrypt for password hashing

## Installation and Setup

### Clone the Repository:
```bash
git clone https://github.com/Vansh-Garg118/Video-Mate.git
```

### Backend Setup:
```bash
cd backend
npm install
```
Create a `.env` file in the root directory and configure the required environment variables as per `.env.sample`.

Start the backend server:
```bash
npm run dev
```

### Frontend Setup:
```bash
cd frontend
npm install
```
Start the frontend server:
```bash
npm run dev
```

## Contact
For any questions or suggestions, please contact me via my socials.

## Acknowledgments
Special thanks to all my instructors for their guidance.

## License
This project is licensed under ChaiAurCode.

