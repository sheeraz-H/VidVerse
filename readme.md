 VideoTube Backend

VideoTube Backend is a scalable, secure, and modular backend for a full-stack video streaming platform.
It supports video uploads, user authentication, social interactions, and is ready for integration with any frontend.

Project Overview

This backend acts as the core engine for VideoTube:

Authentication: Signup and login using JWT and bcrypt.

Video Management: Upload, stream, and store videos on Cloudinary.

Social Features: Likes, comments, and subscriptions.

Admin Features: Manage users, videos, and content moderation.

Database Operations: Efficient CRUD operations with MongoDB and Mongoose.

Middleware & Security: CORS handling, cookie parsing, and environment-based configuration.

Built with modern ES modules for modular and maintainable code.

Tech Stack
Backend

Node.js

Express.js

MongoDB / Mongoose

Mongoose Aggregate Paginate V2

Authentication & Security

JWT

bcrypt

cookie-parser

File Handling & Cloud

Multer

Cloudinary

mime-types

Utilities & Development Tools

dotenv

cors

nodemon

prettier

Key Features

Secure JWT-based authentication

Video upload and streaming with Cloudinary

Likes, comments, and subscriptions

Admin panel for user and content management

Modular architecture for easy extension

Available Scripts

Run the backend in development mode (with hot reload):

npm run dev


Run the backend in production mode:

npm start

Eraser AI Model

The backend integrates an AI model for video enhancement or recommendations.
Check it out here:

Eraser AI Model Link https://app.eraser.io/workspace/CrChO4KBqgtlHIxkGiRV?origin=share

Developer Notes

ES Modules: Modern syntax for imports/exports.

Environment Variables: .env file required for MongoDB & Cloudinary configuration.

Scalable & Modular: Easy to add new routes, controllers, or models.