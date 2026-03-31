# 🗳️ DataPoll – Django Polling Application

DataPoll is a web-based polling application built using Django. It allows users to create polls, vote on them, and view real-time results.

---

## 🚀 Features

- Create custom polls
- Multiple choice voting
- View poll results
- User authentication (login/register/logout)
- Clean UI with static assets support
- Scalable Django project structure

---

## 🏗️ Project Structure
  
  
  
   git clone https://github.com/yourusername/DATA_POLL_web.git
   cd DATA_POLL_web
   ```

2. **Install Dependencies**
   ```bash
   # Install backend dependencies
   npm install

   # Install frontend dependencies
   cd client
   npm install
   ```

3. **Environment Setup**
   Create a `.env` file in the root directory and add your configuration:
   ```env
   PORT=5000
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_secret_key
   ```

4. **Run the Application**
   ```bash
   # Run both frontend and backend
   npm run dev
   