# Backend Boilerplate (Express on AWS Lambda)

A production-style Express REST API starter that runs locally with Node.js and deploys to AWS Lambda with the Serverless Framework.

## Features

- **Auth:** sign-up, login and logout with JWT (24-hour tokens), token blacklisting on logout, and email OTP generation and verification
- **Users:** get, update and delete user endpoints behind an auth middleware
- **Media:** upload, fetch, replace and delete images on AWS S3, served through time-limited pre-signed URLs
- **Email:** Nodemailer service for OTP and notification emails
- **Quality:** Joi and express-validator request validation, central error handling, Winston logging, ESLint, Prettier and Husky hooks
- **Deploy:** `serverless.yml` with an HTTP API trigger on Node.js 20, plus serverless-offline for local runs

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | /user/signup | Create an account |
| POST | /user/login | Log in and get a JWT |
| POST | /user/logout | Log out and blacklist the token |
| POST | /user/generate-otp | Email a one-time code |
| POST | /user/verify-otp | Verify the code |
| GET / PUT / DELETE | /user/:id | Read, update or delete a user |
| POST | /multimedia/upload-pic | Upload an image to S3 |
| GET | /multimedia/get-pic/:fileName | Get a pre-signed URL for an image |
| PUT | /multimedia/update-pic/:fileName | Replace an image |
| DELETE | /multimedia/delete-pic/:fileName | Delete an image |

## Tech stack

Node.js · Express · MongoDB (Mongoose) · AWS Lambda · Serverless Framework · AWS S3 (SDK v3) · JWT · Nodemailer · Joi · Winston

## Running

```bash
npm install
npm run dev              # local Express server
npx serverless offline   # local Lambda emulation
npx serverless deploy    # deploy to AWS
```

Set `MONGODB_URI`, SMTP settings, `EMAIL_FROM`, AWS credentials and the S3 bucket in a `.env` file.
