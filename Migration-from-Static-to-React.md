# AR INFOTEK React Migration Documentation

This documentation outlines the complete process for converting the static HTML website into a component-based React application using Vite and Tailwind CSS.

## Phase 1: Project Initialization

Establish the React development environment using Vite for fast local server performance and optimized builds.

- Initialize the React framework inside the repository:
```
npm create vite@latest . -- --template react
```
- Install the core React dependencies:

```
npm install
```

- Install Tailwind CSS version 3 and its peer dependencies:

```
npm install -D tailwindcss@3 postcss autoprefixer
```
- Generate the required configuration files:

```
npx tailwindcss init -p
```

## Phase 2: Global Configuration

Port the brand identity and global assets into the React environment.

### 1\. Configure Tailwind CSS

Replace the contents of tailwind.config.js with the brand colors and typography settings:
```
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: '#1e5aa8',
        accent: '#ff891c',
        darkbg: '#0b1324',
      },
      fontFamily: {
        sans: ['Inter', 'sans-serif'],
      }
    },
  },
  plugins: [],
}
```

### 2\. Configure Global CSS

Replace the contents of src/index.css to load Tailwind directives and custom scrollbar styling:

```
@tailwind base;
@tailwind components;
@tailwind utilities;

/* Custom scrollbar for better aesthetics */
::-webkit-scrollbar { width: 8px; }
::-webkit-scrollbar-track { background: #f1f1f1; }
::-webkit-scrollbar-thumb { background: #1e5aa8; border-radius: 4px; }
::-webkit-scrollbar-thumb:hover { background: #15427d; }
```

### 3\. Load Brand Typography

Replace existing code in index.html with following that includes the Google Fonts links into the &lt;head&gt; 

```
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800;900&display=swap" rel="stylesheet">
    <title>arinfotek-web</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

### 4\. Manage Static Assets

Move all required images into the /public directory:

```
- arinfotek_logo.png
- GAI (1).png
- serverless.png
- gitops.png
- Cybersecurity.png
```

## Phase 3: Component Architecture

Create a src/components directory. Build the following 10 React components using strict JSX syntax.

### 1\. Header.jsx

Manage the mobile menu overlay using React state.

```
import { useState } from 'react';

export default function Header() {
  const [isMenuOpen, setIsMenuOpen] = useState(false);

  return (
    <header className="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-100 shadow-sm transition-all duration-300">
      <div className="max-w-7xl mx-auto px-6 py-2 flex items-center justify-between">
        
        <a href="#" className="flex items-center hover:opacity-90 transition">
          <img src="/arinfotek_logo.png" alt="AR INFOTEK" className="h-9 md:h-11 w-auto object-contain" />
        </a>

        <nav className="hidden md:flex items-center gap-1 bg-slate-50 p-1 rounded-full border border-slate-100">
          <a href="#" className="px-4 py-1.5 text-xs lg:text-sm font-bold text-slate-600 rounded-full hover:bg-white hover:text-primary hover:shadow-md transition-all duration-300">Home</a>
          <a href="#courses" className="px-4 py-1.5 text-xs lg:text-sm font-bold text-slate-600 rounded-full hover:bg-white hover:text-primary hover:shadow-md transition-all duration-300">Courses</a>
          <a href="#why" className="px-4 py-1.5 text-xs lg:text-sm font-bold text-slate-600 rounded-full hover:bg-white hover:text-primary hover:shadow-md transition-all duration-300">Why Us</a>
          <a href="#projects" className="px-4 py-1.5 text-xs lg:text-sm font-bold text-slate-600 rounded-full hover:bg-white hover:text-primary hover:shadow-md transition-all duration-300">Innovation Labs</a>
          <a href="#internship" className="px-4 py-1.5 text-xs lg:text-sm font-bold text-slate-600 rounded-full hover:bg-white hover:text-primary hover:shadow-md transition-all duration-300">Internship</a>
        </nav>

        <div className="flex items-center gap-3">
          <a href="#contact" className="hidden md:inline-flex items-center justify-center px-5 py-2 rounded-lg font-bold border-2 border-primary text-primary hover:bg-primary/5 transition text-xs lg:text-sm">
            Talk to Us
          </a>
          <a href="#courses" className="hidden md:inline-flex items-center justify-center px-5 py-2 rounded-lg font-bold bg-gradient-to-r from-accent to-orange-600 text-white shadow-md hover:shadow-orange-200 hover:-translate-y-0.5 transition text-xs lg:text-sm">
            View Courses
          </a>
          
          <button onClick={() => setIsMenuOpen(true)} className="md:hidden p-1.5 rounded-lg border border-slate-200 text-slate-600 hover:bg-slate-50 transition">
            <svg className="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M4 6h16M4 12h16M4 18h16"></path>
            </svg>
          </button>
        </div>
      </div>

      {isMenuOpen && (
        <div className="fixed inset-0 z-50">
          <div className="absolute inset-0 bg-slate-900/20 backdrop-blur-sm" onClick={() => setIsMenuOpen(false)}></div>
          <div className="absolute top-0 right-0 h-full w-72 bg-white shadow-2xl p-6 flex flex-col transition-transform">
            <div className="flex items-center justify-between mb-6">
              <div className="font-black text-lg text-primary tracking-tight">MENU</div>
              <button onClick={() => setIsMenuOpen(false)} className="p-1.5 text-slate-400 hover:text-red-500 bg-slate-50 rounded-lg">✕</button>
            </div>
            <div className="flex flex-col space-y-1">
              <a href="#" onClick={() => setIsMenuOpen(false)} className="block px-4 py-2.5 rounded-lg text-slate-600 font-bold hover:bg-slate-50 hover:text-primary transition">Home</a>
              <a href="#courses" onClick={() => setIsMenuOpen(false)} className="block px-4 py-2.5 rounded-lg text-slate-600 font-bold hover:bg-slate-50 hover:text-primary transition">Courses</a>
              <a href="#why" onClick={() => setIsMenuOpen(false)} className="block px-4 py-2.5 rounded-lg text-slate-600 font-bold hover:bg-slate-50 hover:text-primary transition">Why AR INFOTEK</a>
              <a href="#projects" onClick={() => setIsMenuOpen(false)} className="block px-4 py-2.5 rounded-lg text-slate-600 font-bold hover:bg-slate-50 hover:text-primary transition">Innovation Labs</a>
              <a href="#internship" onClick={() => setIsMenuOpen(false)} className="block px-4 py-2.5 rounded-lg text-slate-600 font-bold hover:bg-slate-50 hover:text-primary transition">Internship</a>
              <a href="#contact" onClick={() => setIsMenuOpen(false)} className="block px-4 py-2.5 rounded-lg text-slate-600 font-bold hover:bg-slate-50 hover:text-primary transition">Contact</a>
            </div>
            <div className="mt-auto grid gap-3">
              <a href="#courses" onClick={() => setIsMenuOpen(false)} className="text-center py-3 rounded-lg bg-accent text-white font-bold shadow-lg shadow-orange-200">View Courses</a>
              <a href="#contact" onClick={() => setIsMenuOpen(false)} className="text-center py-3 rounded-lg border-2 border-primary text-primary font-bold">Talk to Us</a>
            </div>
          </div>
        </div>
      )}
    </header>
  );
}
```

### 2\. Hero.jsx

Convert HTML layout tags and CSS class assignments to JSX properties.

```
export default function Hero() {
  return (
    <section id="home" className="relative overflow-hidden min-h-[90vh] flex items-center bg-[#0f172a]">
      <div className="absolute inset-0 bg-gradient-to-br from-[#1e5aa8] via-[#103466] to-[#0f172a]"></div>
      
      <div className="absolute top-[-10%] left-[-10%] w-[500px] h-[500px] bg-blue-400/20 rounded-full blur-[100px]"></div>
      <div className="absolute bottom-[-10%] right-[-10%] w-[500px] h-[500px] bg-accent/20 rounded-full blur-[100px]"></div>
      
      <div className="absolute inset-0 opacity-10" style={{ backgroundImage: 'radial-gradient(#ffffff 1px, transparent 1px)', backgroundSize: '40px 40px' }}></div>

      <div className="max-w-7xl mx-auto px-6 grid lg:grid-cols-12 gap-8 items-center relative z-10 w-full">
        
        <div className="lg:col-span-8 flex flex-col justify-center items-center text-center">
          <div className="flex flex-wrap justify-center gap-3 mb-6">
            <span className="px-4 py-1.5 bg-white/10 text-white rounded-full text-[10px] lg:text-xs font-bold backdrop-blur-md border border-white/20 shadow-lg tracking-wide uppercase">Live • Online</span>
            <span className="px-4 py-1.5 bg-white/10 text-white rounded-full text-[10px] lg:text-xs font-bold backdrop-blur-md border border-white/20 shadow-lg tracking-wide uppercase">Small Cohorts</span>
          </div>

          <h1 className="text-3xl lg:text-6xl font-black text-white leading-loose mb-6 drop-shadow-lg">
            Level-Up Your Tech Career with <br className="hidden lg:block" /> 
            <span className="relative inline-block mt-3 lg:mt-0">
              <span className="absolute -inset-1 bg-accent/50 blur opacity-50 rounded-lg"></span>
              <span className="relative bg-white text-accent px-4 py-1 rounded-xl inline-block shadow-2xl align-middle">AR INFOTEK</span>
            </span>
          </h1>

          <p className="text-blue-100 text-sm lg:text-lg mb-8 max-w-2xl leading-relaxed font-medium mx-auto text-shadow-sm">
            Live instructor-led training in AI/ML, Data Science, DevOps, Cloud (AWS, Azure), Python, and Power BI. Learn by doing.
          </p>

          <div className="flex flex-col sm:flex-row items-center justify-center gap-8 w-full">
            <div className="flex gap-4">
              <a href="#courses" className="px-8 py-3.5 bg-gradient-to-r from-accent to-orange-600 text-white rounded-xl font-bold hover:shadow-[0_0_20px_rgba(255,137,28,0.4)] hover:-translate-y-1 transition text-sm whitespace-nowrap border border-white/10">Browse Courses</a>
              <a href="#contact" className="px-8 py-3.5 bg-white/10 backdrop-blur-md text-white border border-white/30 rounded-xl font-bold hover:bg-white hover:text-primary hover:shadow-lg hover:-translate-y-1 transition text-sm whitespace-nowrap">Get Counselling</a>
            </div>

            <div className="flex gap-8 border-l-0 sm:border-l border-white/20 pl-0 sm:pl-8 mt-4 sm:mt-0">
              <div className="text-center group cursor-default">
                <div className="text-xl lg:text-3xl font-black text-white group-hover:text-accent transition duration-300">3k+</div>
                <div className="text-[10px] text-blue-200 uppercase mt-1 font-bold tracking-wider">Learners</div>
              </div>
              <div className="text-center group cursor-default">
                <div className="text-xl lg:text-3xl font-black text-white group-hover:text-accent transition duration-300">4.8/5</div>
                <div className="text-[10px] text-blue-200 uppercase mt-1 font-bold tracking-wider">Rating</div>
              </div>
              <div className="text-center group cursor-default">
                <div className="text-xl lg:text-3xl font-black text-white group-hover:text-accent transition duration-300">100%</div>
                <div className="text-[10px] text-blue-200 uppercase mt-1 font-bold tracking-wider">Practical</div>
              </div>
            </div>
          </div>
        </div>

        <div className="lg:col-span-4">
          <div className="bg-white/95 backdrop-blur-xl rounded-3xl p-6 shadow-2xl relative border border-white/40 ring-4 ring-white/10">
            <div className="flex justify-between items-center mb-5 border-b border-slate-100 pb-3">
              <h3 className="text-lg font-bold text-slate-800">Upcoming Batches</h3>
              <div className="bg-blue-50 p-1.5 rounded-lg">
                <svg className="w-5 h-5 text-primary" fill="currentColor" viewBox="0 0 24 24"><path d="M19 3h-1V1h-2v2H8V1H6v2H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2zm0 16H5V8h14v11zM7 10h5v5H7z"/></svg>
              </div>
            </div>
            
            <ul className="space-y-3">
              <li className="bg-white p-3 rounded-2xl border border-slate-100 hover:border-accent/50 hover:shadow-md transition group shadow-sm">
                <div className="flex justify-between items-center">
                  <div>
                    <div className="font-bold text-slate-800 text-sm group-hover:text-primary transition">AWS Architect</div>
                    <div className="text-[11px] text-slate-500 font-medium mt-0.5 flex items-center gap-1">
                      <span className="w-1.5 h-1.5 rounded-full bg-green-500"></span> 25 Nov • Weekdays
                    </div>
                  </div>
                  <a href="#contact" className="text-[10px] font-bold text-white bg-accent px-3 py-1.5 rounded-lg shadow-sm hover:bg-orange-600 transition">Enroll</a>
                </div>
              </li>
              <li className="bg-white p-3 rounded-2xl border border-slate-100 hover:border-accent/50 hover:shadow-md transition group shadow-sm">
                <div className="flex justify-between items-center">
                  <div>
                    <div className="font-bold text-slate-800 text-sm group-hover:text-primary transition">Data Science</div>
                    <div className="text-[11px] text-slate-500 font-medium mt-0.5 flex items-center gap-1">
                      <span className="w-1.5 h-1.5 rounded-full bg-green-500"></span> 02 Dec • Weekends
                    </div>
                  </div>
                  <a href="#contact" className="text-[10px] font-bold text-white bg-accent px-3 py-1.5 rounded-lg shadow-sm hover:bg-orange-600 transition">Enroll</a>
                </div>
              </li>
              <li className="bg-white p-3 rounded-2xl border border-slate-100 hover:border-accent/50 hover:shadow-md transition group shadow-sm">
                <div className="flex justify-between items-center">
                  <div>
                    <div className="font-bold text-slate-800 text-sm group-hover:text-primary transition">DevOps Master</div>
                    <div className="text-[11px] text-slate-500 font-medium mt-0.5 flex items-center gap-1">
                      <span className="w-1.5 h-1.5 rounded-full bg-green-500"></span> 09 Dec • Weekdays
                    </div>
                  </div>
                  <a href="#contact" className="text-[10px] font-bold text-white bg-accent px-3 py-1.5 rounded-lg shadow-sm hover:bg-orange-600 transition">Enroll</a>
                </div>
              </li>
            </ul>

            <div className="mt-5">
              <a href="#contact" className="block w-full text-center py-3 rounded-xl border-2 border-primary/10 text-primary font-bold text-xs hover:bg-primary hover:text-white hover:border-primary transition uppercase tracking-wide">
                Request Syllabus
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>
  );
}
```

### 3\. Courses.jsx

Generate course cards dynamically using a Javascript array and the .map() function.

```
export default function Courses() {
  const courseList = [
    {
      id: 1,
      badgeText: "Industry Focused",
      badgeColor: "bg-green-100 text-green-700",
      title: "AWS Cloud Architect",
      desc: "Design scalable architectures, VPC, IAM, EC2, Load Balancing & Security.",
      duration: "16 Weeks Duration",
      level: "Beginner to Advanced"
    },
    {
      id: 2,
      badgeText: "Most Popular",
      badgeColor: "bg-purple-100 text-purple-700",
      title: "Data Science & ML",
      desc: "Python, Pandas, Machine Learning models, and MLOps overview.",
      duration: "14 Weeks Duration",
      level: "Intermediate"
    },
    {
      id: 3,
      badgeText: "Career Switch",
      badgeColor: "bg-blue-100 text-blue-700",
      title: "Cloud & DevOps",
      desc: "AWS/Azure basics, Docker, Kubernetes, CI/CD pipelines & Terraform.",
      duration: "12 Weeks Duration",
      level: "Intermediate"
    },
    {
      id: 4,
      badgeText: "New",
      badgeColor: "bg-yellow-100 text-yellow-800",
      title: "Cybersecurity",
      desc: "Network security, SIEM, threat modeling, and Blue Team labs.",
      duration: "10 Weeks Duration",
      level: "Beginner"
    }
  ];

  return (
    <section id="courses" className="py-20 bg-slate-50">
      <div className="max-w-7xl mx-auto px-6">
        <div className="mb-12">
          <span className="text-accent font-bold uppercase tracking-wider text-sm">Our Programs</span>
          <h2 className="text-3xl md:text-4xl font-extrabold text-darkbg mt-2">In-Demand Tech Skills</h2>
          <div className="h-1.5 w-20 bg-gradient-to-r from-primary to-accent rounded-full mt-4"></div>
        </div>

        <div className="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
          {courseList.map((course) => (
            <div key={course.id} className="bg-white rounded-3xl p-6 shadow-sm border border-slate-100 hover:shadow-xl hover:-translate-y-1 transition duration-300 flex flex-col">
              <div className="flex justify-between items-start mb-4">
                <span className={`${course.badgeColor} text-xs px-2 py-1 rounded-full font-bold`}>
                  {course.badgeText}
                </span>
              </div>
              <h3 className="text-xl font-bold text-darkbg mb-2">{course.title}</h3>
              <p className="text-sm text-slate-600 mb-4 flex-grow">{course.desc}</p>
              <div className="text-xs text-slate-500 mb-4 space-y-1">
                <p>• {course.duration}</p>
                <p>• {course.level}</p>
              </div>
              <div className="grid grid-cols-2 gap-2 mt-auto">
                <a href="#contact" className="py-2 text-center rounded-xl bg-accent text-white text-sm font-bold">Enroll</a>
                <a href="#" className="py-2 text-center rounded-xl border border-primary text-primary text-sm font-bold">Syllabus</a>
              </div>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}
```

### 4\. WhyUs.jsx

Map feature descriptions to the CSS grid layout.

```
export default function WhyUs() {
  const reasons = [
    { title: "Live & Interactive", desc: "No boring recordings. Ask doubts live and collaborate in real time with mentors." },
    { title: "Project-First", desc: "Ship real apps, dashboards, and deployments you can actually show in interviews." },
    { title: "Industry Experts", desc: "Learn directly from senior professionals with deep real-world expertise." },
    { title: "Small Cohorts", desc: "Stay accountable with peer learning and dedicated mentor attention." },
    { title: "Flexible Schedules", desc: "Weekend and weekday batches designed to fit your busy routine." },
    { title: "Certificates", desc: "Get recognized for every skill you master with our course completion certificates." }
  ];

  return (
    <section id="why" className="py-20 bg-white">
      <div className="max-w-7xl mx-auto px-6">
        <div className="text-center max-w-3xl mx-auto mb-16">
          <h2 className="text-3xl font-extrabold text-darkbg">Why AR INFOTEK?</h2>
          <p className="text-slate-600 mt-4">We designed every course to maximize learning speed and career impact.</p>
        </div>
        <div className="grid md:grid-cols-3 gap-8">
          {reasons.map((reason, index) => (
            <div key={index} className="p-6 rounded-2xl bg-slate-50 border border-slate-100">
              <h4 className="text-lg font-bold text-primary mb-2">{reason.title}</h4>
              <p className="text-sm text-slate-600">{reason.desc}</p>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}
```

### 5\. InnovationLabs.jsx

Construct complex component elements by mapping image paths, array tags, and SVG vectors.

```
export default function InnovationLabs() {
  const labs = [
    {
      id: 1,
      image: "/GAI (1).png",
      title: "Generative AI Bot",
      category: "AI & Machine Learning",
      desc: "Build a custom RAG chatbot that reads company PDFs and answers queries using OpenAI GPT-4 & Vector DBs.",
      tags: ["Python", "LangChain"],
      svgPath: "M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm1 17h-2v-2h2v2zm2.07-7.75l-.9.92C13.45 12.9 13 13.5 13 15h-2v-.5c0-1.1.45-2.1 1.17-2.83l1.24-1.26c.37-.36.59-.86.59-1.41 0-1.1-.9-2-2-2s-2 .9-2 2H8c0-2.21 1.79-4 4-4s4 1.79 4 4c0 .88-.36 1.68-.93 2.25z"
    },
    {
      id: 2,
      image: "/serverless.png",
      title: "Serverless Neo-Bank",
      category: "Cloud Computing",
      desc: "Design an event-driven banking backend handling millions of transactions using AWS Lambda & DynamoDB streams.",
      tags: ["AWS Lambda", "DynamoDB"],
      svgPath: "M19.35 10.04C18.67 6.59 15.64 4 12 4 9.11 4 6.6 5.64 5.35 8.04 2.34 8.36 0 10.91 0 14c0 3.31 2.69 6 6 6h13c2.76 0 5-2.24 5-5 0-2.64-2.05-4.78-4.65-4.96z"
    },
    {
      id: 3,
      image: "/gitops.png",
      title: "GitOps K8s Cluster",
      category: "DevOps & CI/CD",
      desc: "Construct a fully automated pipeline. Code pushed to GitHub is deployed to a live K8s cluster with zero downtime.",
      tags: ["Jenkins", "Kubernetes"],
      svgPath: "M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 17.93c-3.95-.49-7-3.85-7-7.93 0-.62.08-1.21.21-1.79L9 15v1c0 1.1.9 2 2 2v1.93zm6.9-2.54c-.26-.81-1-1.39-1.9-1.39h-1v-3c0-.55-.45-1-1-1H8v-2h2c.55 0 1-.45 1-1V7h2c1.1 0 2-.9 2-2v-.41c2.93 1.19 5 4.06 5 7.41 0 2.08-.8 3.97-2.1 5.39z"
    },
    {
      id: 4,
      image: "/Cybersecurity.png",
      title: "SOC Threat Hunter",
      category: "Cybersecurity",
      desc: "Build a live SOC dashboard. Analyze real-time traffic to detect SQL Injections, DDoS, and unauthorized access.",
      tags: ["Splunk", "Wireshark"],
      svgPath: "M12 1L3 5v6c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V5l-9-4zm0 10.99h7c-.53 4.12-3.28 7.79-7 8.94V12H5V6.3l7-3.11v8.8z"
    }
  ];

  return (
    <section id="projects" className="py-24 bg-slate-50 relative overflow-hidden">
      <div className="absolute top-0 right-0 w-[500px] h-[500px] bg-blue-100 rounded-full blur-[100px] opacity-60"></div>
      <div className="absolute bottom-0 left-0 w-[500px] h-[500px] bg-orange-100 rounded-full blur-[100px] opacity-60"></div>

      <div className="max-w-[90rem] mx-auto px-6 relative z-10">
        <div className="text-center max-w-3xl mx-auto mb-16">
          <span className="text-accent font-bold uppercase tracking-wider text-sm border-b-2 border-accent pb-1">Innovation Labs</span>
          <h2 className="text-3xl md:text-5xl font-extrabold text-darkbg mt-6">Build the Future. Live.</h2>
          <p className="text-slate-600 mt-4 text-lg">
            Theory doesn't build careers; code does. You will master these 4 cutting-edge industrial projects from scratch.
          </p>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
          {labs.map((lab) => (
            <div key={lab.id} className="group bg-white rounded-3xl p-6 border border-slate-200 shadow-sm hover:shadow-2xl hover:border-primary/40 transition-all duration-300 relative overflow-hidden flex flex-col">
              <div className="absolute top-0 right-0 p-4 opacity-5 group-hover:opacity-10 transition">
                <svg className="w-32 h-32 text-slate-400" fill="currentColor" viewBox="0 0 24 24">
                  <path d={lab.svgPath}></path>
                </svg>
              </div>
              
              <div className="w-16 h-16 bg-slate-50 rounded-2xl flex items-center justify-center mb-6 shadow-inner p-2">
                <img src={lab.image} alt={lab.title} className="w-full h-full object-contain group-hover:scale-110 transition duration-300" />
              </div>
              
              <h3 className="text-xl font-bold text-slate-800 mb-2">{lab.title}</h3>
              <p className="text-[10px] font-bold text-slate-500 uppercase tracking-wide mb-3">{lab.category}</p>
              <p className="text-sm text-slate-600 mb-6 leading-relaxed flex-grow">{lab.desc}</p>
              
              <div className="flex flex-wrap gap-2 mt-auto">
                {lab.tags.map((tag, i) => (
                  <span key={i} className="px-2 py-1 bg-slate-100 text-slate-600 text-[10px] font-bold rounded border border-slate-200">{tag}</span>
                ))}
              </div>
            </div>
          ))}
        </div>
        
        <div className="mt-16 text-center">
          <a href="#contact" className="inline-block px-8 py-3.5 bg-darkbg text-white font-bold rounded-xl hover:bg-primary transition shadow-xl hover:-translate-y-1">
            Download Project Syllabus
          </a>
        </div>
      </div>
    </section>
  );
}
```

### 6\. Internship.jsx

Store text-heavy lists in separate data arrays to streamline the component file.

```
export default function Internship() {
  const domains = [
    { title: "AI / ML", desc: "Explore AI concepts and build intelligent solutions." },
    { title: "Cloud Computing", desc: "AWS & Azure. Work with leading cloud platforms and services." },
    { title: "Data Science", desc: "Analyze data and extract meaningful insights." },
    { title: "Full Stack Web Development", desc: "Build dynamic web apps from front-end to back-end." },
    { title: "Python Programming", desc: "Build strong coding fundamentals and problem-solving skills." },
    { title: "Mobile App Development", desc: "Create user-friendly Android applications." },
    { title: "DevOps", desc: "Learn CI/CD, automate workflows and deploy like a pro." },
    { title: "Vibe Coding", desc: "Use AI-powered tools to build apps faster with modern workflows." }
  ];

  const benefits = [
    { title: "Real-World Projects", desc: "Work on live projects and solve real industry problems." },
    { title: "Industry Exposure", desc: "Learn tools, technologies & best practices used in top companies." },
    { title: "Resume Building", desc: "Strengthen your resume with hands-on experience." },
    { title: "Interview Preparation", desc: "Get expert guidance for technical & HR interviews." },
    { title: "Internship Certificate", desc: "Earn a recognized certificate upon successful completion." },
    { title: "Expert Mentorship", desc: "Learn from experienced industry professionals and grow." }
  ];

  return (
    <section id="internship" className="py-24 bg-white relative overflow-hidden border-t border-slate-100">
      <div className="max-w-7xl mx-auto px-6 relative z-10">
        <div className="text-center max-w-3xl mx-auto mb-16">
          <span className="text-accent font-bold uppercase tracking-wider text-sm border-b-2 border-accent pb-1">Kickstart Your IT Career</span>
          <h2 className="text-3xl md:text-5xl font-extrabold text-darkbg mt-6">Internship Program 2026</h2>
          <p className="text-slate-600 mt-4 text-lg">Gain real-world experience, build skills, and get industry exposure. Learn today, intern tomorrow, lead your future.</p>
        </div>

        <div className="grid lg:grid-cols-3 gap-8">
          
          <div className="lg:col-span-2">
            <h3 className="text-2xl font-bold text-darkbg mb-6">Internship Domains</h3>
            <div className="grid sm:grid-cols-2 gap-4">
              {domains.map((domain, index) => (
                <div key={index} className="p-5 border border-slate-200 rounded-2xl hover:border-primary hover:shadow-md transition bg-slate-50">
                  <h4 className="font-bold text-primary text-lg mb-1">{domain.title}</h4>
                  <p className="text-sm text-slate-600">{domain.desc}</p>
                </div>
              ))}
            </div>
            
            <h3 className="text-2xl font-bold text-darkbg mt-10 mb-6">Why Join Our Internship?</h3>
            <div className="grid sm:grid-cols-2 gap-4">
              {benefits.map((benefit, index) => (
                <div key={index} className="flex gap-3 items-start">
                  <div className="bg-blue-100 p-2 rounded-lg text-primary font-black mt-1">✓</div>
                  <div>
                    <h4 className="font-bold text-slate-800">{benefit.title}</h4>
                    <p className="text-sm text-slate-600">{benefit.desc}</p>
                  </div>
                </div>
              ))}
            </div>
          </div>

          <div className="space-y-6">
            <div className="bg-slate-50 p-8 rounded-3xl border border-slate-200">
              <h3 className="text-xl font-bold text-darkbg mb-4">Who Can Join?</h3>
              <ul className="space-y-4 text-slate-700 font-medium">
                {['Students pursuing BE 2nd, 3rd and Final Year', 'BCA / BSc 2nd & Final Year', 'MCA 1st & 2nd Year', 'Diploma Students'].map((item, index) => (
                  <li key={index} className="flex gap-3 items-center">
                    <span className="bg-primary text-white p-1 rounded-full text-xs">✓</span> {item}
                  </li>
                ))}
              </ul>
            </div>

            <div className="bg-darkbg text-white p-8 rounded-3xl shadow-2xl relative overflow-hidden border border-slate-700">
              <div className="absolute top-0 right-0 bg-accent text-white text-xs font-bold px-4 py-1 rounded-bl-2xl">SPECIAL PRICE</div>
              
              <div className="mt-4 mb-6">
                <span className="text-5xl font-black text-white">₹1999</span>
                <span className="text-lg text-accent font-bold ml-1">ONLY</span>
              </div>

              <ul className="space-y-3 text-sm text-blue-100 mb-8 border-t border-white/20 pt-6">
                <li className="flex gap-2 items-center">
                  <svg className="w-5 h-5 text-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>
                  Flexible Timings
                </li>
                <li className="flex gap-2 items-center">
                  <svg className="w-5 h-5 text-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path></svg>
                  Live Online Sessions
                </li>
                <li className="flex gap-2 items-center">
                  <svg className="w-5 h-5 text-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"></path></svg>
                  Dedicated Mentor Support
                </li>
              </ul>
              <a href="https://www.arinfotek.co.in/internship.html" className="block w-full text-center py-4 rounded-xl bg-gradient-to-r from-accent to-orange-600 text-white font-bold hover:shadow-[0_0_20px_rgba(255,137,28,0.4)] hover:-translate-y-1 transition">Register Now</a>
            </div>
          </div>
        </div>
      </div>
    </section>
  );
}
```

### 7\. Pricing.jsx

Use conditional logic linked to an isRecommended flag to handle unique CSS styling for specific UI cards.

```
export default function Pricing() {
  const plans = [
    {
      name: "Basic (Group)",
      price: "₹2,999",
      features: ["Live group sessions", "Assignments & quizzes", "Completion certificate"],
      buttonText: "Join Group Batch",
      isRecommended: false
    },
    {
      name: "Standard (1:1)",
      price: "₹14,999",
      features: ["Everything in Basic", "1:1 Mentor Support", "Personalized Project"],
      buttonText: "Start 1:1 Training",
      isRecommended: true
    },
    {
      name: "Advanced",
      price: "₹24,999",
      features: ["Everything in Standard", "Long-term Mentorship", "Dedicated Q&A"],
      buttonText: "Join Advanced",
      isRecommended: false
    }
  ];

  return (
    <section id="pricing" className="py-20 bg-white">
      <div className="max-w-7xl mx-auto px-6">
        <h2 className="text-3xl font-extrabold text-darkbg mb-4">Simple, Transparent Pricing</h2>
        <div className="grid md:grid-cols-3 gap-8 mt-10">
          
          {plans.map((plan, index) => (
            <div 
              key={index} 
              className={`rounded-3xl p-8 relative transition ${
                plan.isRecommended 
                  ? "border-2 border-accent shadow-xl bg-white transform md:-translate-y-4" 
                  : "border border-slate-200 hover:border-primary"
              }`}
            >
              {plan.isRecommended && (
                <div className="absolute top-0 right-0 bg-accent text-white text-xs font-bold px-3 py-1 rounded-bl-xl rounded-tr-xl">
                  RECOMMENDED
                </div>
              )}
              
              <h4 className="text-xl font-bold text-darkbg">{plan.name}</h4>
              <div className="mt-4 flex items-baseline gap-2">
                <span className="text-3xl font-black text-primary">{plan.price}</span>
                <span className="text-sm text-slate-500">/ course</span>
              </div>
              
              <ul className="mt-6 space-y-3 text-sm text-slate-600">
                {plan.features.map((feature, i) => (
                  <li key={i} className={`flex gap-2 ${plan.isRecommended ? "text-darkbg font-medium" : ""}`}>
                    ✓ {feature}
                  </li>
                ))}
              </ul>
              
              <a 
                href="#contact" 
                className={`block w-full text-center mt-8 py-3 rounded-xl font-bold transition ${
                  plan.isRecommended 
                    ? "bg-accent text-white hover:shadow-lg" 
                    : "border-2 border-primary text-primary hover:bg-primary hover:text-white"
                }`}
              >
                {plan.buttonText}
              </a>
            </div>
          ))}

        </div>
      </div>
    </section>
  );
}
```

### 8\. Testimonials.jsx

Map learner reviews into discrete UI blocks.

```
export default function Testimonials() {
  const reviews = [
    {
      quote: "The AWS Cloud Architect course's labs on VPC and IAM helped me design and deploy a production-ready architecture.",
      name: "Harish Kumar",
      role: "Cloud Engineer @ StartupX"
    },
    {
      quote: "Data Science & ML with Python, Pandas, and model building gave me true end-to-end skills for my new job.",
      name: "Vikram Rao",
      role: "Data Analyst @ RetailCorp"
    },
    {
      quote: "The Cloud & DevOps track's Docker/Kubernetes pipelines and CI/CD practice made real deployments feel easy.",
      name: "Neha Sharma",
      role: "DevOps Engineer @ FinTechCo"
    }
  ];

  return (
    <section id="testimonials" className="py-20 bg-slate-50">
      <div className="max-w-7xl mx-auto px-6">
        <h2 className="text-3xl font-extrabold text-darkbg mb-12">What our learners say</h2>
        <div className="grid md:grid-cols-3 gap-6">
          {reviews.map((review, index) => (
            <div key={index} className="bg-white p-8 rounded-3xl shadow-sm">
              <p className="text-slate-600 italic">"{review.quote}"</p>
              <div className="mt-6 font-bold text-darkbg">{review.name}</div>
              <div className="text-xs text-primary">{review.role}</div>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}
```

### 9\. Contact.jsx

Update all input fields with strict self-closing brackets required by JSX syntax.

```
export default function Contact() {
  return (
    <>
      <section className="py-16 px-6">
        <div className="max-w-7xl mx-auto rounded-3xl p-12 bg-gradient-to-r from-primary to-blue-600 text-white shadow-2xl flex flex-col md:flex-row items-center justify-between gap-8">
          <div>
            <h3 className="text-3xl font-black">Ready to start your journey?</h3>
            <p className="mt-2 text-blue-100">Get a free counselling call and course roadmap tailored to you.</p>
          </div>
          <div className="flex gap-4">
            <a href="#contact" className="px-6 py-3 bg-accent text-white rounded-xl font-bold hover:shadow-lg transition">Book a Call</a>
            <a href="#courses" className="px-6 py-3 bg-white text-primary rounded-xl font-bold hover:shadow-lg transition">Explore Programs</a>
          </div>
        </div>
      </section>

      <section id="contact" className="py-20 bg-white">
        <div className="max-w-7xl mx-auto px-6 grid lg:grid-cols-2 gap-12">
          <div className="bg-white p-8 rounded-3xl border border-slate-200 shadow-lg">
            <h3 className="text-2xl font-bold text-darkbg mb-6">Talk to an advisor</h3>
            <form action="https://formspree.io/f/your_form_id" method="POST" className="grid gap-4">
              <div className="grid md:grid-cols-2 gap-4">
                <div>
                  <label className="text-sm font-semibold text-darkbg">Full Name</label>
                  <input type="text" name="name" className="mt-1 w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-primary focus:outline-none" placeholder="Your Name" required />
                </div>
                <div>
                  <label className="text-sm font-semibold text-darkbg">Email</label>
                  <input type="email" name="email" className="mt-1 w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-primary focus:outline-none" placeholder="you@example.com" required />
                </div>
              </div>
              <div className="grid md:grid-cols-2 gap-4">
                <div>
                  <label className="text-sm font-semibold text-darkbg">Phone</label>
                  <input type="tel" name="phone" className="mt-1 w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-primary focus:outline-none" placeholder="+91-XXXX-XXXXXX" />
                </div>
                <div>
                  <label className="text-sm font-semibold text-darkbg">Course Interest</label>
                  <select name="course" className="mt-1 w-full px-4 py-3 rounded-xl border border-slate-300 bg-white focus:border-primary focus:outline-none">
                    <option>AWS Cloud Architect</option>
                    <option>Data Science & ML</option>
                    <option>Cloud & DevOps</option>
                    <option>Cybersecurity</option>
                  </select>
                </div>
              </div>
              <div>
                <label className="text-sm font-semibold text-darkbg">Message</label>
                <textarea name="message" rows="4" className="mt-1 w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-primary focus:outline-none" placeholder="Tell us about your goals..."></textarea>
              </div>
              <button type="submit" className="w-full py-4 rounded-xl bg-primary text-white font-bold hover:shadow-xl transition">Send Message</button>
              <p className="text-xs text-center text-slate-500 mt-2">We typically reply within 24 hours.</p>
            </form>
          </div>

          <div className="space-y-6">
            <div className="bg-slate-50 p-8 rounded-3xl border border-slate-100">
              <h4 className="text-xl font-bold text-darkbg mb-2">Batches & Timings</h4>
              <p className="text-slate-600 mb-4">Weekday: Mon-Fri, 7–9 PM IST <br /> Weekend: Sat-Sun, 10 AM–1 PM IST</p>
              <div className="flex flex-wrap gap-2">
                <span className="bg-white px-3 py-1 rounded-full text-xs font-bold border">Live Online</span>
                <span className="bg-white px-3 py-1 rounded-full text-xs font-bold border">Recordings Access</span>
              </div>
            </div>
            <div className="bg-slate-50 p-8 rounded-3xl border border-slate-100">
              <h4 className="text-xl font-bold text-darkbg mb-4">Reach Us</h4>
              <ul className="space-y-3 text-slate-700">
                <li><span className="font-bold text-primary">Email:</span> admissions@arinfotek.co.in</li>
                <li><span className="font-bold text-primary">Phone:</span> +91-9487107253</li>
                <li><span className="font-bold text-primary">WhatsApp:</span> +91-9487107253</li>
              </ul>
            </div>
          </div>
        </div>
      </section>
    </>
  );
}
```

### 10\. Footer.jsx

Configure static linking logic and update the copyright year.

```
export default function Footer() {
  return (
    <footer className="bg-primary text-slate-200 py-12">
      <div className="max-w-7xl mx-auto px-6 grid md:grid-cols-4 gap-8">
        <div>
          <div className="flex items-center gap-2 mb-4">
            <span className="text-2xl font-black text-white">AR INFOTEK</span>
          </div>
          <p className="text-sm text-slate-300">Practical, mentor-led online IT training to accelerate your career.</p>
        </div>
        <div>
          <h5 className="font-bold text-accent mb-4">Programs</h5>
          <ul className="space-y-2 text-sm">
            <li><a href="#courses" className="hover:text-white">AWS Architect</a></li>
            <li><a href="#courses" className="hover:text-white">Data Science</a></li>
            <li><a href="#courses" className="hover:text-white">DevOps</a></li>
          </ul>
        </div>
        <div>
          <h5 className="font-bold text-accent mb-4">Company</h5>
          <ul className="space-y-2 text-sm">
            <li><a href="#why" className="hover:text-white">Why Us</a></li>
            <li><a href="#instructors" className="hover:text-white">Instructors</a></li>
            <li><a href="#testimonials" className="hover:text-white">Testimonials</a></li>
          </ul>
        </div>
        <div>
          <h5 className="font-bold text-accent mb-4">Legal</h5>
          <ul className="space-y-2 text-sm">
            <li><a href="#" className="hover:text-white">Terms</a></li>
            <li><a href="#" className="hover:text-white">Privacy</a></li>
          </ul>
        </div>
      </div>
      <div className="text-center text-xs text-slate-400 mt-12 border-t border-white/10 pt-6">
        © 2026 AR INFOTEK – All rights reserved.
      </div>
    </footer>
  );
}
```

## Phase 4: Application Assembly

Construct the single-page application structure by rendering all distinct components in the main layout wrapper.

### Assemble App.jsx

Replace the entire contents of src/App.jsx with this sequence. It mirrors the exact flow of the original HTML document.

```
import Header from './components/Header';
import Hero from './components/Hero';
import Courses from './components/Courses';
import WhyUs from './components/WhyUs';
import InnovationLabs from './components/InnovationLabs';
import Internship from './components/Internship';
import Pricing from './components/Pricing';
import Testimonials from './components/Testimonials';
import Contact from './components/Contact';
import Footer from './components/Footer';

function App() {
  return (
    <div className="bg-white text-slate-800 antialiased font-sans">
      <Header />
      <main>
        <Hero />
        <Courses />
        <WhyUs />
        <InnovationLabs />
        <Internship />
        <Pricing />
        <Testimonials />
        <Contact />
      </main>
      <Footer />
    </div>
  );
}

export default App;
```

## Phase 5: Run Webserver & Test React output

- Run the local webserver
```
npm run dev
```
- copy the localhost url and run in a browser to see the output