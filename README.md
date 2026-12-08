# LinkedIn Clone — Professional Networking Platform

A full-stack social and professional networking web application inspired by LinkedIn. It enables professionals to build profiles, grow their network, share posts, interact in real time, and message connections directly.

- **Live Demo:** [linkdinproject-1.onrender.com](https://linkdinproject-1.onrender.com)
- **Repository:** [linkedin-clone](https://github.com/milon1000000/linkedin-clone)

---

## Key Features

- **Real-Time Direct Messaging:** Instant user-to-user chat powered by Socket.io.
- **Networking & Connections:** User search, suggested connections, and bidirectional connection requests (pending/accepted).
- **Interactive Feed & Notifications:** Publish posts, like and comment, and receive real-time engagement notifications.
- **Customizable Profiles:** Update user bio details, profile media, and custom skills lists.

---

## Tech Stack

- **Frontend:** React, Tailwind CSS
- **Backend:** Node.js, Express.js, Socket.io
- **Database:** MongoDB

---

## Environment Variables

Create a `.env` file in the root (or respective frontend/backend folders):

```env
PORT=5000
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/linkedin_clone
JWT_SECRET=your_jwt_secret
CLIENT_URL=http://localhost:5173
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

---

## Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/milon1000000/linkedin-clone.git
cd linkedin-clone

# 2. Install dependencies (run in frontend/backend folders if separated)
npm install

# 3. Configure environment variables
# Add .env using the example above

# 4. Start the development server
npm run dev
```

---

## Author

**Md. Mahinur Rahman Milon**
- Portfolio: [milon-protfolio-omega-self.vercel.app](https://milon-protfolio-omega-self.vercel.app/)
- GitHub: [@milon1000000](https://github.com/milon1000000)
- LinkedIn: [md-mahinur-rahman-milon](https://www.linkedin.com/in/md-mahinur-rahman-milon-a70748317)
