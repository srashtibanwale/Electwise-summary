Electwise - Voting Application Interview Guide**

## **🎯 Project Overview (30 seconds pitch)**
"Electwise is a **secure digital voting system** built with **Node.js, Express, and MongoDB**. It allows voters to cast votes using their government ID (Aadhar card), ensures **one-vote-per-person**, and provides **real-time vote counting**. The system has role-based access with **admin** capabilities for candidate management and **JWT-based authentication** for security."

---

## **🏗️ Technical Architecture**

### **Tech Stack:**
- **Backend:** Node.js + Express.js
- **Database:** MongoDB with Mongoose ODM
- **Authentication:** JWT (JSON Web Tokens)
- **Security:** bcryptjs for password hashing
- **Server:** Nodemon for development

### **Project Structure:**
```/dev/null/structure.txt#L1-7
├── models/          (Data schemas)
│   ├── user.js      (Voter/Admin schema)
│   ├── candidate.js (Candidate schema)
├── routes/          (API endpoints)
│   ├── userRoutes.js
│   ├── candidateRoutes.js
├── jwt.js           (Authentication middleware)
└── server.js        (Entry point)
```

---

## **✨ Key Features (Must Mention)**

### **1. User Management**
- **Signup/Login** using unique Aadhar card number
- **Role-based system:** Voter vs Admin
- **Password management** with bcrypt hashing
- **JWT authentication** for secure sessions

### **2. Voting System**
- **One-vote-per-person** enforcement (tracked via `isVoted` flag)
- Voters must be authenticated
- **Admins cannot vote** (business logic)
- Vote records include user reference and timestamp

### **3. Candidate Management** (Admin Only)
- Create, Update, Delete candidates
- Track votes per candidate
- Vote count automatically increments

### **4. Live Results**
- Real-time vote count endpoint
- Public candidate list
- Vote tracking with user references

---

## **🔑 Important Technical Implementations**

### **1. Security Features:**
- **Pre-save hook** in User model to hash passwords
- **comparePassword** method for authentication
- **JWT middleware** to protect routes
- **Role-based authorization** (isAdmin check)

### **2. Database Design:**
```/dev/null/schema.txt#L1-15
User Schema:
- name, age, email, mobile, address
- aadharCardNumber (unique identifier)
- password (hashed)
- role (voter/admin)
- isVoted (boolean flag)

Candidate Schema:
- name, party, age
- votes (array of user references)
- voteCount (auto-incremented)
```

### **3. Key API Endpoints:**
```/dev/null/endpoints.txt#L1-13
User Routes (/user):
- POST /signup - Register new voter
- GET /login - Authenticate user
- GET /profile - View profile (protected)
- PUT /profile/password - Change password (protected)

Candidate Routes (/candidate):
- POST / - Add candidate (admin only)
- PUT /:id - Update candidate (admin only)
- DELETE /:id - Remove candidate (admin only)
- POST /vote/:candidateId - Cast vote (voter only)
- GET /vote/count - Live vote results (public)
- GET /candidateList - View all candidates (public)
```

---

## **💡 Interview Talking Points**

### **What problems does it solve?**
- Prevents **duplicate voting** through Aadhar verification
- Ensures **transparency** with live vote counting
- Provides **secure authentication** to prevent fraud
- Separates **admin and voter responsibilities**

### **Design Decisions:**
1. **Why JWT?** - Stateless authentication, scalable for distributed systems
2. **Why MongoDB?** - Flexible schema for candidate data, easy to scale
3. **Why bcrypt?** - Industry-standard password hashing with salt
4. **Why separate routes?** - Modular architecture, easier to maintain

### **Challenges You Solved:**
- Preventing admin from voting (role-based logic)
- Ensuring single vote per user (isVoted flag)
- Secure password storage (pre-save hooks)
- Protected routes with middleware

---

## **🚀 Possible Improvements (If Asked)**

1. **Add frontend** with React/Vue for better UX
2. **Email/SMS notifications** after voting
3. **Voting period management** (start/end dates)
4. **Better error handling** and validation
5. **Rate limiting** to prevent brute force attacks
6. **Audit logs** for admin actions
7. **Environment variables** for JWT secret (currently hardcoded)

---

## **🎤 Sample Interview Q&A**

**Q: How do you prevent duplicate voting?**
*A: Two-layer protection - unique Aadhar card prevents multiple accounts, and `isVoted` boolean flag prevents voting twice from same account.*

**Q: What if an admin tries to vote?**
*A: The `/vote/:candidateId` endpoint checks user role and returns 403 error if admin attempts to vote.*

**Q: How is authentication handled?**
*A: JWT tokens generated after login, stored in authorization header. Middleware verifies token on protected routes.*

**Q: How do you handle password security?**
*A: Passwords are hashed using bcrypt with salt (10 rounds) via Mongoose pre-save hook. Plain passwords never stored.*

---

## **⚡ Quick Technical Facts to Remember**
- **Port:** 3000 (configurable)
- **Database:** Local MongoDB on port 27017
- **Password hashing:** bcrypt with 10 salt rounds
- **JWT Secret:** Currently hardcoded (improvement opportunity)
- **Authentication:** Bearer token in Authorization header

---

**Good luck with your interview! Focus on explaining the security features, role-based access control, and how you prevent duplicate voting - these are the most impressive aspects of your project.** 
