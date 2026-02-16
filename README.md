# MongoDB CRUD Application

A complete RESTful API with full CRUD (Create, Read, Update, Delete) operations using Node.js, Express, and MongoDB.

## Features

✅ **Create** - Add new users  
✅ **Read** - Get all users or a specific user  
✅ **Update** - Modify existing user data  
✅ **Delete** - Remove users from database  
✅ Email validation  
✅ Password field hiding in responses  
✅ Error handling  
✅ Input validation  
✅ Ready for deployment on Render

---

## Prerequisites

Before starting, you need:
1. **Node.js** installed (v14 or higher)
2. **MongoDB Atlas** account (free tier available)
3. **Render** account (free tier available)

---

## 📦 Installation & Setup

### Step 1: Extract the Files
Extract the zip file to your desired location.

### Step 2: Install Dependencies
```bash
cd complete-mongodb-crud-app
npm install
```

### Step 3: MongoDB Atlas Setup

1. **Create MongoDB Atlas Account**
   - Go to https://www.mongodb.com/cloud/atlas
   - Sign up for free
   - Create a new cluster (choose FREE tier - M0)

2. **Setup Database Access**
   - Go to "Database Access" in left sidebar
   - Click "Add New Database User"
   - Choose "Password" authentication
   - Create username and password (save these!)
   - Grant "Read and write to any database" permission

3. **Setup Network Access**
   - Go to "Network Access" in left sidebar
   - Click "Add IP Address"
   - Click "Allow Access from Anywhere" (0.0.0.0/0)
   - Confirm

4. **Get Connection String**
   - Go to "Database" in left sidebar
   - Click "Connect" on your cluster
   - Select "Connect your application"
   - Copy the connection string
   - It looks like: `mongodb+srv://username:<password>@cluster.mongodb.net/`

### Step 4: Environment Variables
1. Create a `.env` file in the root directory
2. Copy contents from `.env.example`
3. Replace with your actual MongoDB connection string:

```env
MONGO_URI=mongodb+srv://your-username:your-password@your-cluster.mongodb.net/your-database-name?retryWrites=true&w=majority
PORT=5000
```

**Important:** Replace:
- `your-username` - your MongoDB username
- `your-password` - your MongoDB password
- `your-cluster` - your cluster name
- `your-database-name` - any name you want for your database

---

## 🚀 Running Locally

### Development Mode (with auto-restart)
```bash
npm run dev
```

### Production Mode
```bash
npm start
```

Server will run on: http://localhost:5000

---

## 📡 API Endpoints

### Base URL
```
Local: http://localhost:5000
Deployed: https://your-app-name.onrender.com
```

### 1. Get API Info
```http
GET /
```
Returns welcome message and available endpoints.

### 2. Create User (CREATE)
```http
POST /api/users
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "age": 25
}
```

### 3. Get All Users (READ)
```http
GET /api/users
```

### 4. Get Single User (READ)
```http
GET /api/users/{user_id}
```
Replace `{user_id}` with actual MongoDB ObjectId.

### 5. Update User (UPDATE)
```http
PUT /api/users/{user_id}
Content-Type: application/json

{
  "name": "Jane Doe",
  "age": 26
}
```

### 6. Delete User (DELETE)
```http
DELETE /api/users/{user_id}
```

---

## 🌐 Deployment on Render

### Step 1: Prepare Your Code

1. Create a GitHub repository
2. Push your code to GitHub:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/your-username/your-repo-name.git
git push -u origin main
```

### Step 2: Deploy to Render

1. **Create Render Account**
   - Go to https://render.com
   - Sign up with GitHub

2. **Create New Web Service**
   - Click "New +" button
   - Select "Web Service"
   - Connect your GitHub repository
   - Select the repository with your code

3. **Configure Web Service**
   - **Name:** mongodb-crud-api (or any name)
   - **Region:** Choose closest to you
   - **Branch:** main
   - **Root Directory:** (leave empty)
   - **Environment:** Node
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Plan:** Free

4. **Add Environment Variables**
   - Click "Advanced" or go to "Environment" tab
   - Add the following environment variable:
     - **Key:** `MONGO_URI`
     - **Value:** Your complete MongoDB connection string
   
   Example:
   ```
   mongodb+srv://myuser:mypassword@cluster0.xxxxx.mongodb.net/mydb?retryWrites=true&w=majority
   ```

5. **Deploy**
   - Click "Create Web Service"
   - Wait 2-5 minutes for deployment
   - Your app will be live at: `https://your-app-name.onrender.com`

---

## 🧪 Testing the API

### Using cURL

**Create User:**
```bash
curl -X POST https://your-app-name.onrender.com/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Test User","email":"test@example.com","password":"test123","age":25}'
```

**Get All Users:**
```bash
curl https://your-app-name.onrender.com/api/users
```

**Get Single User:**
```bash
curl https://your-app-name.onrender.com/api/users/{user_id}
```

**Update User:**
```bash
curl -X PUT https://your-app-name.onrender.com/api/users/{user_id} \
  -H "Content-Type: application/json" \
  -d '{"name":"Updated Name","age":30}'
```

**Delete User:**
```bash
curl -X DELETE https://your-app-name.onrender.com/api/users/{user_id}
```

### Using Postman or Insomnia
1. Download Postman: https://www.postman.com/downloads/
2. Create new requests for each endpoint
3. Set method (GET, POST, PUT, DELETE)
4. Add your URL
5. For POST/PUT, add JSON body

---

## 📁 Project Structure

```
complete-mongodb-crud-app/
│
├── index.js              # Main application file
├── package.json          # Dependencies and scripts
├── .env.example          # Environment variables template
├── .gitignore           # Files to ignore in git
└── README.md            # This file
```

---

## ⚠️ Important Notes

1. **Never commit `.env` file** - It contains sensitive data
2. **MongoDB Atlas IP Whitelist** - Allow 0.0.0.0/0 for Render deployment
3. **Free Tier Limitations:**
   - Render free tier may spin down after inactivity (30 seconds to wake up)
   - MongoDB Atlas free tier has 512MB storage limit
4. **Password Security** - In production, hash passwords using bcrypt
5. **Validation** - Email format is validated automatically

---

## 🐛 Troubleshooting

### Problem: Can't connect to MongoDB
**Solution:** 
- Check MongoDB Atlas IP whitelist (should have 0.0.0.0/0)
- Verify connection string is correct
- Ensure username/password don't have special characters (URL encode them)

### Problem: Render deployment fails
**Solution:**
- Check build logs in Render dashboard
- Verify `npm start` command works locally
- Ensure all environment variables are set

### Problem: API returns 404
**Solution:**
- Check the URL is correct
- Ensure the endpoint path is correct
- Check Render logs for errors

---

## 📚 Additional Resources

- **MongoDB Atlas:** https://www.mongodb.com/docs/atlas/
- **Express.js:** https://expressjs.com/
- **Render Docs:** https://render.com/docs
- **Mongoose:** https://mongoosejs.com/docs/guide.html

---

## 📝 Response Examples

### Success Response
```json
{
  "success": true,
  "message": "User created successfully",
  "data": {
    "_id": "65abc123...",
    "name": "John Doe",
    "email": "john@example.com",
    "age": 25,
    "createdAt": "2024-01-20T10:30:00.000Z",
    "updatedAt": "2024-01-20T10:30:00.000Z"
  }
}
```

### Error Response
```json
{
  "success": false,
  "error": "User with this email already exists"
}
```

---

## 👤 Support

If you encounter any issues:
1. Check the troubleshooting section
2. Review Render logs
3. Verify MongoDB Atlas connection
4. Check all environment variables are set correctly

---

## 📄 License

ISC

---

**Made with ❤️ using Node.js, Express, and MongoDB**
