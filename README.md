# Pro-Stack AI

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Live Demo](https://img.shields.io/badge/Live_Demo-prostackai.vercel.app-green?style=flat-square)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini_API-blueviolet?style=for-the-badge&logo=google&logoColor=white)

Pro-Stack AI is an AI-powered career platform designed to streamline the job application process. It leverages large language models to automate the creation of professional resumes, cover letters, and personalized career roadmaps.

### ✨ Features

*   **AI Resume Builder**: Generate professional, ATS-friendly resumes with intelligent AI assistance, reducing creation time from hours to seconds.
*   **AI Cover Letter Generator**: Create tailored cover letters specific to any job description using AI.
*   **AI Roadmap Generator**: Get personalized career learning paths complete with timelines and resource suggestions.
*   **ATS Resume Checker**: Evaluate your resume's compatibility with Applicant Tracking Systems, providing a score from 0-100.
*   **Job Recommendations**: AI-driven job matching based on your resume and career goals.
*   **LinkedIn PDF Converter**: Upload your LinkedIn profile PDF to instantly generate a professional resume.
*   **AI Background Remover**: Easily remove backgrounds from profile pictures for a polished look.
*   **20+ Premium Templates**: Access a library of ATS-friendly resume designs, including 5 free and 15 premium options.
*   **Payment Integration**: Secure subscription management via PayFast for premium features.

### 🚀 Live Demo

Explore the platform live: [https://prostackai.vercel.app](https://prostackai.vercel.app)

### 🛠️ Tech Stack

| Category      | Technology    | Description                                       |
| :------------ | :------------ | :------------------------------------------------ |
| **Frontend**  | `React.js`    | Modern JavaScript library for building UIs.       |
|               | `Tailwind CSS`| Utility-first CSS framework for rapid styling.    |
| **Backend**   | `Node.js`     | JavaScript runtime for server-side logic.         |
|               | `Express.js`  | Fast, unopinionated, minimalist web framework.    |
|               | `Mongoose`    | MongoDB object data modeling (ODM) for Node.js.   |
| **Database**  | `MongoDB`     | NoSQL database for flexible data storage.         |
| **AI/ML**     | `Gemini API`  | Google's advanced LLM for content generation.     |
| **Auth**      | `JWT`         | JSON Web Tokens for secure authentication.        |
| **Payments**  | `PayFast API` | Payment gateway integration for subscriptions.    |
| **Deployment**| `Vercel`      | Frontend deployment for React applications.       |
|               | `Render`      | Backend deployment for Node.js services.          |

### 📦 Installation

To get a local copy up and running, follow these steps.

1.  Clone the repository:
    bash
    git clone https://github.com/your-username/prostack-ai.git
    cd prostack-ai
    
2.  Install dependencies for both client and server (assuming a monorepo structure, adjust if separate):
    bash
    # For the root directory (if monorepo) or server directory
    npm install

    # If client is in a 'client' subdirectory
    cd client
    npm install
    cd ..
    
3.  Create a `.env` file in the root (and `client` if applicable) based on `.env.example` and fill in your environment variables (e.g., Gemini API key, MongoDB URI, JWT secret, PayFast credentials).
    bash
    cp .env.example .env
    # Edit .env with your specific values
    
4.  Start the development servers:
    bash
    # For the backend (from root or server directory)
    npm run dev

    # For the frontend (from client directory, if separate)
    # cd client
    # npm start # or npm run dev, depending on your client setup
    

### 💻 Usage

The core AI functionality can be integrated and used as follows (example for backend AI service):

javascript
// Example of using an AI content generation utility
const { generateResume } = require('./server/utils/geminiService'); // Assuming a utility file

async function createJobSeekerResume(userData) {
  try {
    const resumeContent = await generateResume({
      name: userData.name,
      experience: userData.experience,
      skills: userData.skills,
      // ... other relevant user data
    });
    console.log('Generated Resume:', resumeContent);
    return resumeContent;
  } catch (error) {
    console.error('Error generating resume:', error);
    throw error;
  }
}

// Example call:
// createJobSeekerResume({ name: "Jane Doe", experience: "5 years as Software Engineer", skills: "React, Node.js, AWS" });


### 📁 Project Structure


prostack-ai/
├── client/                 # React frontend application
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/       # API calls to backend
│   │   ├── context/
│   │   └── App.js
│   ├── .env.example
│   └── package.json
├── server/                 # Node.js/Express.js backend API
│   ├── config/             # Database connection, environment setup
│   ├── controllers/        # Business logic for routes
│   ├── models/             # Mongoose schemas
│   ├── routes/             # API endpoints
│   ├── utils/              # Helper functions (e.g., Gemini API interaction, JWT, PayFast)
│   ├── middleware/
│   ├── .env.example
│   ├── server.js           # Main server entry point
│   └── package.json
├── .env.example            # Root environment variables (if applicable)
├── .gitignore
├── LICENSE
└── README.md


### 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

### 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

