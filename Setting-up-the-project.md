# Backend

Navigation to Backend
```
cd backend 
```

Installation of packages 
```
npm install  
```
# Frontend
Navigation to the Frontend
```
cd frontend 
```
Install the Dependencies
```
npm install  
```

# Configuration
## Database
In the backend, the configuration file can be found under config/default.json.

There you will find the ConnectionOptions and the ConnectionString for MongoDB.

Optional you can also create your own ConnectionString as environment variables in a .env file in the backend directory or as a local environment variable:
```
MONGODB_URI
```
For example, the .env file could look like this:
```
MONGODB_URI=mongodb://127.0.0.1:27017/Pawsome_Care
```

# Backend
By default, the server responds on port 80.
Optional the port can be configured as an environment variable in a .env file in the backend directory or as a local environment variable:
```
PORT
```
If you want to use port 444, the .env file would look like this:
```
PORT=444
```
To receive an email confirmation via Nodemailer, an email, password, and email service (recommended hotmail) can be specified in a .env file in the backend directory or as local environment variables from which the confirmation email will be sent. This is optional, as the absence will simply mean no confirmation is sent.
Email, password, and service are specified as follows:
```
NODEMAILER_USER
NODEMAILER_PASS
NODEMAILER_SERVICE
```
So if you want to receive a confirmation link from the email "PawsomeCare@hotmail.com" with the password "P4$$W0Rt!", the .env file must look like this:
```
NODEMAILER_USER=PawsomeCare@hotmail.com
NODEMAILER_PASS=P4$$W0Rt!
NODEMAILER_SERVICE=hotmail
```

## Frontend
In the frontend directory, a new .env file must be created with the following environment variables:
```
REACT_APP_SERVER=http://localhost:80/api
REACT_APP_GOOGLE_API_KEY //(Must have the value of the Google API key to access the API services.)
```
# Starting
## Backend and Database
The backend and the database can be started with the following command:
```
cd backend
npm start
```

## Frontend
To start React, enter the following command:
```
cd frontend
npm start
```

## Testing
To test in the backend, enter the following command:
```
cd backend
npm test
```
