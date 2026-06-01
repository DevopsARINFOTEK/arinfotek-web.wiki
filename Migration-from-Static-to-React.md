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
/\*\* @type {import('tailwindcss').Config} \*/  
export default {  
content: \[  
"./index.html",  
"./src/\*\*/\*.{js,ts,jsx,tsx}",  
\],  
theme: {  
extend: {  
colors: {  
primary: '#1e5aa8',  
accent: '#ff891c',  
darkbg: '#0b1324',  
},  
fontFamily: {  
sans: \['Inter', 'sans-serif'\],  
}  
},  
},  
plugins: \[\],  
}
```

### 2\. Configure Global CSS

Replace the contents of src/index.css to load Tailwind directives and custom scrollbar styling:

```
@tailwind base;  
@tailwind components;  
@tailwind utilities;  
<br/>::-webkit-scrollbar { width: 8px; }  
::-webkit-scrollbar-track { background: #f1f1f1; }  
::-webkit-scrollbar-thumb { background: #1e5aa8; border-radius: 4px; }  
::-webkit-scrollbar-thumb:hover { background: #15427d; }
```

### 3\. Load Brand Typography

Insert the Google Fonts links into the &lt;head&gt; section of the public index.html file:

```
&lt;link rel="preconnect" href="<https://fonts.googleapis.com>"&gt;  
&lt;link rel="preconnect" href="<https://fonts.gstatic.com>" crossorigin&gt;  
&lt;link href="<https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800;900&display=swap>" rel="stylesheet"&gt;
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
<br/>export default function Header() {  
const \[isMenuOpen, setIsMenuOpen\] = useState(false);  
<br/>return (  
&lt;header className="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-100 shadow-sm transition-all duration-300"&gt;  
&lt;div className="max-w-7xl mx-auto px-6 py-2 flex items-center justify-between"&gt;  
<br/>&lt;a href="#" className="flex items-center hover:opacity-90 transition"&gt;  
&lt;img src="/arinfotek_logo.png" alt="AR INFOTEK" className="h-9 md:h-11 w-auto object-contain" /&gt;  
&lt;/a&gt;  
<br/>&lt;nav className="hidden md:flex items-center gap-1 bg-slate-50 p-1 rounded-full border border-slate-100"&gt;  
&lt;a href="#" className="px-4 py-1.5 text-xs lg:text-sm font-bold text-slate-600 rounded-full hover:bg-white hover:text-primary hover:shadow-md transition-all duration-300"&gt;Home&lt;/a&gt;  
&lt;a href="#courses" className="px-4 py-1.5 text-xs lg:text-sm font-bold text-slate-600 rounded-full hover:bg-white hover:text-primary hover:shadow-md transition-all duration-300"&gt;Courses&lt;/a&gt;  
&lt;a href="#why" className="px-4 py-1.5 text-xs lg:text-sm font-bold text-slate-600 rounded-full hover:bg-white hover:text-primary hover:shadow-md transition-all duration-300"&gt;Why Us&lt;/a&gt;  
&lt;a href="#projects" className="px-4 py-1.5 text-xs lg:text-sm font-bold text-slate-600 rounded-full hover:bg-white hover:text-primary hover:shadow-md transition-all duration-300"&gt;Innovation Labs&lt;/a&gt;  
&lt;a href="#internship" className="px-4 py-1.5 text-xs lg:text-sm font-bold text-slate-600 rounded-full hover:bg-white hover:text-primary hover:shadow-md transition-all duration-300"&gt;Internship&lt;/a&gt;  
&lt;/nav&gt;  
<br/>&lt;div className="flex items-center gap-3"&gt;  
&lt;a href="#contact" className="hidden md:inline-flex items-center justify-center px-5 py-2 rounded-lg font-bold border-2 border-primary text-primary hover:bg-primary/5 transition text-xs lg:text-sm"&gt;  
Talk to Us  
&lt;/a&gt;  
&lt;a href="#courses" className="hidden md:inline-flex items-center justify-center px-5 py-2 rounded-lg font-bold bg-gradient-to-r from-accent to-orange-600 text-white shadow-md hover:shadow-orange-200 hover:-translate-y-0.5 transition text-xs lg:text-sm"&gt;  
View Courses  
&lt;/a&gt;  
<br/>&lt;button onClick={() =&gt; setIsMenuOpen(true)} className="md:hidden p-1.5 rounded-lg border border-slate-200 text-slate-600 hover:bg-slate-50 transition">  
&lt;svg className="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"&gt;  
&lt;path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M4 6h16M4 12h16M4 18h16"&gt;&lt;/path&gt;  
&lt;/svg&gt;  
&lt;/button&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
<br/>{isMenuOpen && (  
&lt;div className="fixed inset-0 z-50"&gt;  
&lt;div className="absolute inset-0 bg-slate-900/20 backdrop-blur-sm" onClick={() =&gt; setIsMenuOpen(false)}>&lt;/div&gt;  
&lt;div className="absolute top-0 right-0 h-full w-72 bg-white shadow-2xl p-6 flex flex-col transition-transform"&gt;  
&lt;div className="flex items-center justify-between mb-6"&gt;  
&lt;div className="font-black text-lg text-primary tracking-tight"&gt;MENU&lt;/div&gt;  
&lt;button onClick={() =&gt; setIsMenuOpen(false)} className="p-1.5 text-slate-400 hover:text-red-500 bg-slate-50 rounded-lg">✕&lt;/button&gt;  
&lt;/div&gt;  
&lt;div className="flex flex-col space-y-1"&gt;  
&lt;a href="#" onClick={() =&gt; setIsMenuOpen(false)} className="block px-4 py-2.5 rounded-lg text-slate-600 font-bold hover:bg-slate-50 hover:text-primary transition">Home&lt;/a&gt;  
&lt;a href="#courses" onClick={() =&gt; setIsMenuOpen(false)} className="block px-4 py-2.5 rounded-lg text-slate-600 font-bold hover:bg-slate-50 hover:text-primary transition">Courses&lt;/a&gt;  
&lt;a href="#why" onClick={() =&gt; setIsMenuOpen(false)} className="block px-4 py-2.5 rounded-lg text-slate-600 font-bold hover:bg-slate-50 hover:text-primary transition">Why AR INFOTEK&lt;/a&gt;  
&lt;a href="#projects" onClick={() =&gt; setIsMenuOpen(false)} className="block px-4 py-2.5 rounded-lg text-slate-600 font-bold hover:bg-slate-50 hover:text-primary transition">Innovation Labs&lt;/a&gt;  
&lt;a href="#internship" onClick={() =&gt; setIsMenuOpen(false)} className="block px-4 py-2.5 rounded-lg text-slate-600 font-bold hover:bg-slate-50 hover:text-primary transition">Internship&lt;/a&gt;  
&lt;a href="#contact" onClick={() =&gt; setIsMenuOpen(false)} className="block px-4 py-2.5 rounded-lg text-slate-600 font-bold hover:bg-slate-50 hover:text-primary transition">Contact&lt;/a&gt;  
&lt;/div&gt;  
&lt;div className="mt-auto grid gap-3"&gt;  
&lt;a href="#courses" onClick={() =&gt; setIsMenuOpen(false)} className="text-center py-3 rounded-lg bg-accent text-white font-bold shadow-lg shadow-orange-200">View Courses&lt;/a&gt;  
&lt;a href="#contact" onClick={() =&gt; setIsMenuOpen(false)} className="text-center py-3 rounded-lg border-2 border-primary text-primary font-bold">Talk to Us&lt;/a&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
)}  
&lt;/header&gt;  
);  
}
```

### 2\. Hero.jsx

Convert HTML layout tags and CSS class assignments to JSX properties.

```
export default function Hero() {  
return (  
&lt;section id="home" className="relative overflow-hidden min-h-\[90vh\] flex items-center bg-\[#0f172a\]"&gt;  
&lt;div className="absolute inset-0 bg-gradient-to-br from-\[#1e5aa8\] via-\[#103466\] to-\[#0f172a\]"&gt;&lt;/div&gt;  
<br/>&lt;div className="absolute top-\[-10%\] left-\[-10%\] w-\[500px\] h-\[500px\] bg-blue-400/20 rounded-full blur-\[100px\]"&gt;&lt;/div&gt;  
&lt;div className="absolute bottom-\[-10%\] right-\[-10%\] w-\[500px\] h-\[500px\] bg-accent/20 rounded-full blur-\[100px\]"&gt;&lt;/div&gt;  
<br/>&lt;div className="absolute inset-0 opacity-10" style={{ backgroundImage: 'radial-gradient(#ffffff 1px, transparent 1px)', backgroundSize: '40px 40px' }}&gt;&lt;/div&gt;  
<br/>&lt;div className="max-w-7xl mx-auto px-6 grid lg:grid-cols-12 gap-8 items-center relative z-10 w-full"&gt;  
<br/>&lt;div className="lg:col-span-8 flex flex-col justify-center items-center text-center"&gt;  
&lt;div className="flex flex-wrap justify-center gap-3 mb-6"&gt;  
&lt;span className="px-4 py-1.5 bg-white/10 text-white rounded-full text-\[10px\] lg:text-xs font-bold backdrop-blur-md border border-white/20 shadow-lg tracking-wide uppercase"&gt;Live • Online&lt;/span&gt;  
&lt;span className="px-4 py-1.5 bg-white/10 text-white rounded-full text-\[10px\] lg:text-xs font-bold backdrop-blur-md border border-white/20 shadow-lg tracking-wide uppercase"&gt;Small Cohorts&lt;/span&gt;  
&lt;/div&gt;  
<br/>&lt;h1 className="text-3xl lg:text-6xl font-black text-white leading-loose mb-6 drop-shadow-lg"&gt;  
Level-Up Your Tech Career with &lt;br className="hidden lg:block" /&gt;  
&lt;span className="relative inline-block mt-3 lg:mt-0"&gt;  
&lt;span className="absolute -inset-1 bg-accent/50 blur opacity-50 rounded-lg"&gt;&lt;/span&gt;  
&lt;span className="relative bg-white text-accent px-4 py-1 rounded-xl inline-block shadow-2xl align-middle"&gt;AR INFOTEK&lt;/span&gt;  
&lt;/span&gt;  
&lt;/h1&gt;  
<br/>&lt;p className="text-blue-100 text-sm lg:text-lg mb-8 max-w-2xl leading-relaxed font-medium mx-auto text-shadow-sm"&gt;  
Live instructor-led training in AI/ML, Data Science, DevOps, Cloud (AWS, Azure), Python, and Power BI. Learn by doing.  
&lt;/p&gt;  
<br/>&lt;div className="flex flex-col sm:flex-row items-center justify-center gap-8 w-full"&gt;  
&lt;div className="flex gap-4"&gt;  
&lt;a href="#courses" className="px-8 py-3.5 bg-gradient-to-r from-accent to-orange-600 text-white rounded-xl font-bold hover:shadow-\[0_0_20px_rgba(255,137,28,0.4)\] hover:-translate-y-1 transition text-sm whitespace-nowrap border border-white/10"&gt;Browse Courses&lt;/a&gt;  
&lt;a href="#contact" className="px-8 py-3.5 bg-white/10 backdrop-blur-md text-white border border-white/30 rounded-xl font-bold hover:bg-white hover:text-primary hover:shadow-lg hover:-translate-y-1 transition text-sm whitespace-nowrap"&gt;Get Counselling&lt;/a&gt;  
&lt;/div&gt;  
<br/>&lt;div className="flex gap-8 border-l-0 sm:border-l border-white/20 pl-0 sm:pl-8 mt-4 sm:mt-0"&gt;  
&lt;div className="text-center group cursor-default"&gt;  
&lt;div className="text-xl lg:text-3xl font-black text-white group-hover:text-accent transition duration-300"&gt;3k+&lt;/div&gt;  
&lt;div className="text-\[10px\] text-blue-200 uppercase mt-1 font-bold tracking-wider"&gt;Learners&lt;/div&gt;  
&lt;/div&gt;  
&lt;div className="text-center group cursor-default"&gt;  
&lt;div className="text-xl lg:text-3xl font-black text-white group-hover:text-accent transition duration-300"&gt;4.8/5&lt;/div&gt;  
&lt;div className="text-\[10px\] text-blue-200 uppercase mt-1 font-bold tracking-wider"&gt;Rating&lt;/div&gt;  
&lt;/div&gt;  
&lt;div className="text-center group cursor-default"&gt;  
&lt;div className="text-xl lg:text-3xl font-black text-white group-hover:text-accent transition duration-300"&gt;100%&lt;/div&gt;  
&lt;div className="text-\[10px\] text-blue-200 uppercase mt-1 font-bold tracking-wider"&gt;Practical&lt;/div&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
<br/>&lt;div className="lg:col-span-4"&gt;  
&lt;div className="bg-white/95 backdrop-blur-xl rounded-3xl p-6 shadow-2xl relative border border-white/40 ring-4 ring-white/10"&gt;  
&lt;div className="flex justify-between items-center mb-5 border-b border-slate-100 pb-3"&gt;  
&lt;h3 className="text-lg font-bold text-slate-800"&gt;Upcoming Batches&lt;/h3&gt;  
&lt;div className="bg-blue-50 p-1.5 rounded-lg"&gt;  
&lt;svg className="w-5 h-5 text-primary" fill="currentColor" viewBox="0 0 24 24"&gt;&lt;path d="M19 3h-1V1h-2v2H8V1H6v2H5c-1.1 0-2.9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2zm0 16H5V8h14v11zM7 10h5v5H7z"/&gt;&lt;/svg&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
<br/>&lt;ul className="space-y-3"&gt;  
&lt;li className="bg-white p-3 rounded-2xl border border-slate-100 hover:border-accent/50 hover:shadow-md transition group shadow-sm"&gt;  
&lt;div className="flex justify-between items-center"&gt;  
&lt;div&gt;  
&lt;div className="font-bold text-slate-800 text-sm group-hover:text-primary transition"&gt;AWS Architect&lt;/div&gt;  
&lt;div className="text-\[11px\] text-slate-500 font-medium mt-0.5 flex items-center gap-1"&gt;  
&lt;span className="w-1.5 h-1.5 rounded-full bg-green-500"&gt;&lt;/span&gt; 25 Nov • Weekdays  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;a href="#contact" className="text-\[10px\] font-bold text-white bg-accent px-3 py-1.5 rounded-lg shadow-sm hover:bg-orange-600 transition"&gt;Enroll&lt;/a&gt;  
&lt;/div&gt;  
&lt;/li&gt;  
&lt;li className="bg-white p-3 rounded-2xl border border-slate-100 hover:border-accent/50 hover:shadow-md transition group shadow-sm"&gt;  
&lt;div className="flex justify-between items-center"&gt;  
&lt;div&gt;  
&lt;div className="font-bold text-slate-800 text-sm group-hover:text-primary transition"&gt;Data Science&lt;/div&gt;  
&lt;div className="text-\[11px\] text-slate-500 font-medium mt-0.5 flex items-center gap-1"&gt;  
&lt;span className="w-1.5 h-1.5 rounded-full bg-green-500"&gt;&lt;/span&gt; 02 Dec • Weekends  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;a href="#contact" className="text-\[10px\] font-bold text-white bg-accent px-3 py-1.5 rounded-lg shadow-sm hover:bg-orange-600 transition"&gt;Enroll&lt;/a&gt;  
&lt;/div&gt;  
&lt;/li&gt;  
&lt;li className="bg-white p-3 rounded-2xl border border-slate-100 hover:border-accent/50 hover:shadow-md transition group shadow-sm"&gt;  
&lt;div className="flex justify-between items-center"&gt;  
&lt;div&gt;  
&lt;div className="font-bold text-slate-800 text-sm group-hover:text-primary transition"&gt;DevOps Master&lt;/div&gt;  
&lt;div className="text-\[11px\] text-slate-500 font-medium mt-0.5 flex items-center gap-1"&gt;  
&lt;span className="w-1.5 h-1.5 rounded-full bg-green-500"&gt;&lt;/span&gt; 09 Dec • Weekdays  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;a href="#contact" className="text-\[10px\] font-bold text-white bg-accent px-3 py-1.5 rounded-lg shadow-sm hover:bg-orange-600 transition"&gt;Enroll&lt;/a&gt;  
&lt;/div&gt;  
&lt;/li&gt;  
&lt;/ul&gt;  
<br/>&lt;div className="mt-5"&gt;  
&lt;a href="#contact" className="block w-full text-center py-3 rounded-xl border-2 border-primary/10 text-primary font-bold text-xs hover:bg-primary hover:text-white hover:border-primary transition uppercase tracking-wide"&gt;  
Request Syllabus  
&lt;/a&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;/section&gt;  
);  
}
```

### 3\. Courses.jsx

Generate course cards dynamically using a Javascript array and the .map() function.

```
export default function Courses() {  
const courseList = \[  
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
\];  
<br/>return (  
&lt;section id="courses" className="py-20 bg-slate-50"&gt;  
&lt;div className="max-w-7xl mx-auto px-6"&gt;  
&lt;div className="mb-12"&gt;  
&lt;span className="text-accent font-bold uppercase tracking-wider text-sm"&gt;Our Programs&lt;/span&gt;  
&lt;h2 className="text-3xl md:text-4xl font-extrabold text-darkbg mt-2"&gt;In-Demand Tech Skills&lt;/h2&gt;  
&lt;div className="h-1.5 w-20 bg-gradient-to-r from-primary to-accent rounded-full mt-4"&gt;&lt;/div&gt;  
&lt;/div&gt;  
<br/>&lt;div className="grid md:grid-cols-2 lg:grid-cols-4 gap-6"&gt;  
{courseList.map((course) => (  
&lt;div key={course.id} className="bg-white rounded-3xl p-6 shadow-sm border border-slate-100 hover:shadow-xl hover:-translate-y-1 transition duration-300 flex flex-col"&gt;  
&lt;div className="flex justify-between items-start mb-4"&gt;  
&lt;span className={\`\${course.badgeColor} text-xs px-2 py-1 rounded-full font-bold\`}&gt;  
{course.badgeText}  
&lt;/span&gt;  
&lt;/div&gt;  
&lt;h3 className="text-xl font-bold text-darkbg mb-2"&gt;{course.title}&lt;/h3&gt;  
&lt;p className="text-sm text-slate-600 mb-4 flex-grow"&gt;{course.desc}&lt;/p&gt;  
&lt;div className="text-xs text-slate-500 mb-4 space-y-1"&gt;  
&lt;p&gt;• {course.duration}&lt;/p&gt;  
&lt;p&gt;• {course.level}&lt;/p&gt;  
&lt;/div&gt;  
&lt;div className="grid grid-cols-2 gap-2 mt-auto"&gt;  
&lt;a href="#contact" className="py-2 text-center rounded-xl bg-accent text-white text-sm font-bold"&gt;Enroll&lt;/a&gt;  
&lt;a href="#" className="py-2 text-center rounded-xl border border-primary text-primary text-sm font-bold"&gt;Syllabus&lt;/a&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
))}  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;/section&gt;  
);  
}
```

### 4\. WhyUs.jsx

Map feature descriptions to the CSS grid layout.

```
export default function WhyUs() {  
const reasons = \[  
{ title: "Live & Interactive", desc: "No boring recordings. Ask doubts live and collaborate in real time with mentors." },  
{ title: "Project-First", desc: "Ship real apps, dashboards, and deployments you can actually show in interviews." },  
{ title: "Industry Experts", desc: "Learn directly from senior professionals with deep real-world expertise." },  
{ title: "Small Cohorts", desc: "Stay accountable with peer learning and dedicated mentor attention." },  
{ title: "Flexible Schedules", desc: "Weekend and weekday batches designed to fit your busy routine." },  
{ title: "Certificates", desc: "Get recognized for every skill you master with our course completion certificates." }  
\];  
<br/>return (  
&lt;section id="why" className="py-20 bg-white"&gt;  
&lt;div className="max-w-7xl mx-auto px-6"&gt;  
&lt;div className="text-center max-w-3xl mx-auto mb-16"&gt;  
&lt;h2 className="text-3xl font-extrabold text-darkbg"&gt;Why AR INFOTEK?&lt;/h2&gt;  
&lt;p className="text-slate-600 mt-4"&gt;We designed every course to maximize learning speed and career impact.&lt;/p&gt;  
&lt;/div&gt;  
&lt;div className="grid md:grid-cols-3 gap-8"&gt;  
{reasons.map((reason, index) => (  
&lt;div key={index} className="p-6 rounded-2xl bg-slate-50 border border-slate-100"&gt;  
&lt;h4 className="text-lg font-bold text-primary mb-2"&gt;{reason.title}&lt;/h4&gt;  
&lt;p className="text-sm text-slate-600"&gt;{reason.desc}&lt;/p&gt;  
&lt;/div&gt;  
))}  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;/section&gt;  
);  
}
```

### 5\. InnovationLabs.jsx

Construct complex component elements by mapping image paths, array tags, and SVG vectors.

```
export default function InnovationLabs() {  
const labs = \[  
{  
id: 1,  
image: "/GAI (1).png",  
title: "Generative AI Bot",  
category: "AI & Machine Learning",  
desc: "Build a custom RAG chatbot that reads company PDFs and answers queries using OpenAI GPT-4 & Vector DBs.",  
tags: \["Python", "LangChain"\],  
svgPath: "M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm1 17h-2v-2h2v2zm2.07-7.75l-.9.92C13.45 12.9 13 13.5 13 15h-2v-.5c0-1.1.45-2.1 1.17-2.83l1.24-1.26c.37-.36.59-.86.59-1.41 0-1.1-.9-2-2-2s-2.9-2 2H8c0-2.21 1.79-4 4-4s4 1.79 4 4c0.88-.36 1.68-.93 2.25z"  
},  
{  
id: 2,  
image: "/serverless.png",  
title: "Serverless Neo-Bank",  
category: "Cloud Computing",  
desc: "Design an event-driven banking backend handling millions of transactions using AWS Lambda & DynamoDB streams.",  
tags: \["AWS Lambda", "DynamoDB"\],  
svgPath: "M19.35 10.04C18.67 6.59 15.64 4 12 4 9.11 4 6.6 5.64 5.35 8.04 2.34 8.36 0 10.91 0 14c0 3.31 2.69 6 6 6h13c2.76 0 5-2.24 5-5 0-2.64-2.05-4.78-4.65-4.96z"  
},  
{  
id: 3,  
image: "/gitops.png",  
title: "GitOps K8s Cluster",  
category: "DevOps & CI/CD",  
desc: "Construct a fully automated pipeline. Code pushed to GitHub is deployed to a live K8s cluster with zero downtime.",  
tags: \["Jenkins", "Kubernetes"\],  
svgPath: "M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 17.93c-3.95-.49-7-3.85-7-7.93 0-.62.08-1.21.21-1.79L9 15v1c0 1.1.9 2 2 2v1.93zm6.9-2.54c-.26-.81-1-1.39-1.9-1.39h-1v-3c0-.55-.45-1-1-1H8v-2h2c.55 0 1-.45 1-1V7h2c1.1 0 2-.9 2-2v-.41c2.93 1.19 5 4.06 5 7.41 0 2.08-.8 3.97-2.1 5.39z"  
},  
{  
id: 4,  
image: "/Cybersecurity.png",  
title: "SOC Threat Hunter",  
category: "Cybersecurity",  
desc: "Build a live SOC dashboard. Analyze real-time traffic to detect SQL Injections, DDoS, and unauthorized access.",  
tags: \["Splunk", "Wireshark"\],  
svgPath: "M12 1L3 5v6c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V5l-9-4zm0 10.99h7c-.53 4.12-3.28 7.79-7 8.94V12H5V6.3l7-3.11v8.8z"  
}  
\];  
<br/>return (  
&lt;section id="projects" className="py-24 bg-slate-50 relative overflow-hidden"&gt;  
&lt;div className="absolute top-0 right-0 w-\[500px\] h-\[500px\] bg-blue-100 rounded-full blur-\[100px\] opacity-60"&gt;&lt;/div&gt;  
&lt;div className="absolute bottom-0 left-0 w-\[500px\] h-\[500px\] bg-orange-100 rounded-full blur-\[100px\] opacity-60"&gt;&lt;/div&gt;  
<br/>&lt;div className="max-w-\[90rem\] mx-auto px-6 relative z-10"&gt;  
&lt;div className="text-center max-w-3xl mx-auto mb-16"&gt;  
&lt;span className="text-accent font-bold uppercase tracking-wider text-sm border-b-2 border-accent pb-1"&gt;Innovation Labs&lt;/span&gt;  
&lt;h2 className="text-3xl md:text-5xl font-extrabold text-darkbg mt-6"&gt;Build the Future. Live.&lt;/h2&gt;  
&lt;p className="text-slate-600 mt-4 text-lg"&gt;  
Theory doesn't build careers; code does. You will master these 4 cutting-edge industrial projects from scratch.  
&lt;/p&gt;  
&lt;/div&gt;  
<br/>&lt;div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6"&gt;  
{labs.map((lab) => (  
&lt;div key={lab.id} className="group bg-white rounded-3xl p-6 border border-slate-200 shadow-sm hover:shadow-2xl hover:border-primary/40 transition-all duration-300 relative overflow-hidden flex flex-col"&gt;  
&lt;div className="absolute top-0 right-0 p-4 opacity-5 group-hover:opacity-10 transition"&gt;  
&lt;svg className="w-32 h-32 text-slate-400" fill="currentColor" viewBox="0 0 24 24"&gt;  
&lt;path d={lab.svgPath}&gt;&lt;/path&gt;  
&lt;/svg&gt;  
&lt;/div&gt;  
<br/>&lt;div className="w-16 h-16 bg-slate-50 rounded-2xl flex items-center justify-center mb-6 shadow-inner p-2"&gt;  
&lt;img src={lab.image} alt={lab.title} className="w-full h-full object-contain group-hover:scale-110 transition duration-300" /&gt;  
&lt;/div&gt;  
<br/>&lt;h3 className="text-xl font-bold text-slate-800 mb-2"&gt;{lab.title}&lt;/h3&gt;  
&lt;p className="text-\[10px\] font-bold text-slate-500 uppercase tracking-wide mb-3"&gt;{lab.category}&lt;/p&gt;  
&lt;p className="text-sm text-slate-600 mb-6 leading-relaxed flex-grow"&gt;{lab.desc}&lt;/p&gt;  
<br/>&lt;div className="flex flex-wrap gap-2 mt-auto"&gt;  
{lab.tags.map((tag, i) => (  
&lt;span key={i} className="px-2 py-1 bg-slate-100 text-slate-600 text-\[10px\] font-bold rounded border border-slate-200"&gt;{tag}&lt;/span&gt;  
))}  
&lt;/div&gt;  
&lt;/div&gt;  
))}  
&lt;/div&gt;  
<br/>&lt;div className="mt-16 text-center"&gt;  
&lt;a href="#contact" className="inline-block px-8 py-3.5 bg-darkbg text-white font-bold rounded-xl hover:bg-primary transition shadow-xl hover:-translate-y-1"&gt;  
Download Project Syllabus  
&lt;/a&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;/section&gt;  
);  
}
```

### 6\. Internship.jsx

Store text-heavy lists in separate data arrays to streamline the component file.

```
export default function Internship() {  
const domains = \[  
{ title: "AI / ML", desc: "Explore AI concepts and build intelligent solutions." },  
{ title: "Cloud Computing", desc: "AWS & Azure. Work with leading cloud platforms and services." },  
{ title: "Data Science", desc: "Analyze data and extract meaningful insights." },  
{ title: "Full Stack Web Development", desc: "Build dynamic web apps from front-end to back-end." },  
{ title: "Python Programming", desc: "Build strong coding fundamentals and problem-solving skills." },  
{ title: "Mobile App Development", desc: "Create user-friendly Android applications." },  
{ title: "DevOps", desc: "Learn CI/CD, automate workflows and deploy like a pro." },  
{ title: "Vibe Coding", desc: "Use AI-powered tools to build apps faster with modern workflows." }  
\];  
<br/>const benefits = \[  
{ title: "Real-World Projects", desc: "Work on live projects and solve real industry problems." },  
{ title: "Industry Exposure", desc: "Learn tools, technologies & best practices used in top companies." },  
{ title: "Resume Building", desc: "Strengthen your resume with hands-on experience." },  
{ title: "Interview Preparation", desc: "Get expert guidance for technical & HR interviews." },  
{ title: "Internship Certificate", desc: "Earn a recognized certificate upon successful completion." },  
{ title: "Expert Mentorship", desc: "Learn from experienced industry professionals and grow." }  
\];  
<br/>return (  
&lt;section id="internship" className="py-24 bg-white relative overflow-hidden border-t border-slate-100"&gt;  
&lt;div className="max-w-7xl mx-auto px-6 relative z-10"&gt;  
&lt;div className="text-center max-w-3xl mx-auto mb-16"&gt;  
&lt;span className="text-accent font-bold uppercase tracking-wider text-sm border-b-2 border-accent pb-1"&gt;Kickstart Your IT Career&lt;/span&gt;  
&lt;h2 className="text-3xl md:text-5xl font-extrabold text-darkbg mt-6"&gt;Internship Program 2026&lt;/h2&gt;  
&lt;p className="text-slate-600 mt-4 text-lg"&gt;Gain real-world experience, build skills, and get industry exposure. Learn today, intern tomorrow, lead your future.&lt;/p&gt;  
&lt;/div&gt;  
<br/>&lt;div className="grid lg:grid-cols-3 gap-8"&gt;  
<br/>&lt;div className="lg:col-span-2"&gt;  
&lt;h3 className="text-2xl font-bold text-darkbg mb-6"&gt;Internship Domains&lt;/h3&gt;  
&lt;div className="grid sm:grid-cols-2 gap-4"&gt;  
{domains.map((domain, index) => (  
&lt;div key={index} className="p-5 border border-slate-200 rounded-2xl hover:border-primary hover:shadow-md transition bg-slate-50"&gt;  
&lt;h4 className="font-bold text-primary text-lg mb-1"&gt;{domain.title}&lt;/h4&gt;  
&lt;p className="text-sm text-slate-600"&gt;{domain.desc}&lt;/p&gt;  
&lt;/div&gt;  
))}  
&lt;/div&gt;  
<br/>&lt;h3 className="text-2xl font-bold text-darkbg mt-10 mb-6"&gt;Why Join Our Internship?&lt;/h3&gt;  
&lt;div className="grid sm:grid-cols-2 gap-4"&gt;  
{benefits.map((benefit, index) => (  
&lt;div key={index} className="flex gap-3 items-start"&gt;  
&lt;div className="bg-blue-100 p-2 rounded-lg text-primary font-black mt-1"&gt;✓&lt;/div&gt;  
&lt;div&gt;  
&lt;h4 className="font-bold text-slate-800"&gt;{benefit.title}&lt;/h4&gt;  
&lt;p className="text-sm text-slate-600"&gt;{benefit.desc}&lt;/p&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
))}  
&lt;/div&gt;  
&lt;/div&gt;  
<br/>&lt;div className="space-y-6"&gt;  
&lt;div className="bg-slate-50 p-8 rounded-3xl border border-slate-200"&gt;  
&lt;h3 className="text-xl font-bold text-darkbg mb-4"&gt;Who Can Join?&lt;/h3&gt;  
&lt;ul className="space-y-4 text-slate-700 font-medium"&gt;  
{\['Students pursuing BE 2nd, 3rd and Final Year', 'BCA / BSc 2nd & Final Year', 'MCA 1st & 2nd Year', 'Diploma Students'\].map((item, index) => (  
&lt;li key={index} className="flex gap-3 items-center"&gt;  
&lt;span className="bg-primary text-white p-1 rounded-full text-xs"&gt;✓&lt;/span&gt; {item}  
&lt;/li&gt;  
))}  
&lt;/ul&gt;  
&lt;/div&gt;  
<br/>&lt;div className="bg-darkbg text-white p-8 rounded-3xl shadow-2xl relative overflow-hidden border border-slate-700"&gt;  
&lt;div className="absolute top-0 right-0 bg-accent text-white text-xs font-bold px-4 py-1 rounded-bl-2xl"&gt;SPECIAL PRICE&lt;/div&gt;  
<br/>&lt;div className="mt-4 mb-6"&gt;  
&lt;span className="text-5xl font-black text-white"&gt;₹1999&lt;/span&gt;  
&lt;span className="text-lg text-accent font-bold ml-1"&gt;ONLY&lt;/span&gt;  
&lt;/div&gt;  
<br/>&lt;ul className="space-y-3 text-sm text-blue-100 mb-8 border-t border-white/20 pt-6"&gt;  
&lt;li className="flex gap-2 items-center"&gt;  
&lt;svg className="w-5 h-5 text-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24"&gt;&lt;path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"&gt;&lt;/path&gt;&lt;/svg&gt;  
Flexible Timings  
&lt;/li&gt;  
&lt;li className="flex gap-2 items-center"&gt;  
&lt;svg className="w-5 h-5 text-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24"&gt;&lt;path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"&gt;&lt;/path&gt;&lt;/svg&gt;  
Live Online Sessions  
&lt;/li&gt;  
&lt;li className="flex gap-2 items-center"&gt;  
&lt;svg className="w-5 h-5 text-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24"&gt;&lt;path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"&gt;&lt;/path&gt;&lt;/svg&gt;  
Dedicated Mentor Support  
&lt;/li&gt;  
&lt;/ul&gt;  
&lt;a href="<https://www.arinfotek.co.in/internship.html>" className="block w-full text-center py-4 rounded-xl bg-gradient-to-r from-accent to-orange-600 text-white font-bold hover:shadow-\[0_0_20px_rgba(255,137,28,0.4)\] hover:-translate-y-1 transition"&gt;Register Now&lt;/a&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;/section&gt;  
);  
}
```

### 7\. Pricing.jsx

Use conditional logic linked to an isRecommended flag to handle unique CSS styling for specific UI cards.

```
export default function Pricing() {  
const plans = \[  
{  
name: "Basic (Group)",  
price: "₹2,999",  
features: \["Live group sessions", "Assignments & quizzes", "Completion certificate"\],  
buttonText: "Join Group Batch",  
isRecommended: false  
},  
{  
name: "Standard (1:1)",  
price: "₹14,999",  
features: \["Everything in Basic", "1:1 Mentor Support", "Personalized Project"\],  
buttonText: "Start 1:1 Training",  
isRecommended: true  
},  
{  
name: "Advanced",  
price: "₹24,999",  
features: \["Everything in Standard", "Long-term Mentorship", "Dedicated Q&A"\],  
buttonText: "Join Advanced",  
isRecommended: false  
}  
\];  
<br/>return (  
&lt;section id="pricing" className="py-20 bg-white"&gt;  
&lt;div className="max-w-7xl mx-auto px-6"&gt;  
&lt;h2 className="text-3xl font-extrabold text-darkbg mb-4"&gt;Simple, Transparent Pricing&lt;/h2&gt;  
&lt;div className="grid md:grid-cols-3 gap-8 mt-10"&gt;  
<br/>{plans.map((plan, index) => (

<div  
key={index}  
className={\`rounded-3xl p-8 relative transition \${  
plan.isRecommended? "border-2 border-accent shadow-xl bg-white transform md:-translate-y-4"  
: "border border-slate-200 hover:border-primary"  
}\`}  
\>  
{plan.isRecommended && (  
&lt;div className="absolute top-0 right-0 bg-accent text-white text-xs font-bold px-3 py-1 rounded-bl-xl rounded-tr-xl"&gt;  
RECOMMENDED  
&lt;/div&gt;  
)}  
<br/>&lt;h4 className="text-xl font-bold text-darkbg"&gt;{plan.name}&lt;/h4&gt;  
&lt;div className="mt-4 flex items-baseline gap-2"&gt;  
&lt;span className="text-3xl font-black text-primary"&gt;{plan.price}&lt;/span&gt;  
&lt;span className="text-sm text-slate-500"&gt;/ course&lt;/span&gt;  
&lt;/div&gt;  
<br/>&lt;ul className="mt-6 space-y-3 text-sm text-slate-600"&gt;  
{plan.features.map((feature, i) => (  
&lt;li key={i} className={\`flex gap-2 \${plan.isRecommended? "text-darkbg font-medium" : ""}\`}&gt;  
✓ {feature}  
&lt;/li&gt;  
))}  
&lt;/ul&gt;  
<br/><a  
href="#contact"  
className={\`block w-full text-center mt-8 py-3 rounded-xl font-bold transition \${  
plan.isRecommended? "bg-accent text-white hover:shadow-lg"  
: "border-2 border-primary text-primary hover:bg-primary hover:text-white"  
}\`}  
\>  
{plan.buttonText}  
&lt;/a&gt;  
&lt;/div&gt;  
))}  
<br/>&lt;/div&gt;  
&lt;/div&gt;  
&lt;/section&gt;  
);  
}
```

### 8\. Testimonials.jsx

Map learner reviews into discrete UI blocks.

```
export default function Testimonials() {  
const reviews = \[  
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
\];  
<br/>return (  
&lt;section id="testimonials" className="py-20 bg-slate-50"&gt;  
&lt;div className="max-w-7xl mx-auto px-6"&gt;  
&lt;h2 className="text-3xl font-extrabold text-darkbg mb-12"&gt;What our learners say&lt;/h2&gt;  
&lt;div className="grid md:grid-cols-3 gap-6"&gt;  
{reviews.map((review, index) => (  
&lt;div key={index} className="bg-white p-8 rounded-3xl shadow-sm"&gt;  
&lt;p className="text-slate-600 italic"&gt;"{review.quote}"&lt;/p&gt;  
&lt;div className="mt-6 font-bold text-darkbg"&gt;{review.name}&lt;/div&gt;  
&lt;div className="text-xs text-primary"&gt;{review.role}&lt;/div&gt;  
&lt;/div&gt;  
))}  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;/section&gt;  
);  
}
```

### 9\. Contact.jsx

Update all input fields with strict self-closing brackets required by JSX syntax.

```
export default function Contact() {  
return (  
<>  
&lt;section className="py-16 px-6"&gt;  
&lt;div className="max-w-7xl mx-auto rounded-3xl p-12 bg-gradient-to-r from-primary to-blue-600 text-white shadow-2xl flex flex-col md:flex-row items-center justify-between gap-8"&gt;  
&lt;div&gt;  
&lt;h3 className="text-3xl font-black"&gt;Ready to start your journey?&lt;/h3&gt;  
&lt;p className="mt-2 text-blue-100"&gt;Get a free counselling call and course roadmap tailored to you.&lt;/p&gt;  
&lt;/div&gt;  
&lt;div className="flex gap-4"&gt;  
&lt;a href="#contact" className="px-6 py-3 bg-accent text-white rounded-xl font-bold hover:shadow-lg transition"&gt;Book a Call&lt;/a&gt;  
&lt;a href="#courses" className="px-6 py-3 bg-white text-primary rounded-xl font-bold hover:shadow-lg transition"&gt;Explore Programs&lt;/a&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;/section&gt;  
<br/>&lt;section id="contact" className="py-20 bg-white"&gt;  
&lt;div className="max-w-7xl mx-auto px-6 grid lg:grid-cols-2 gap-12"&gt;  
&lt;div className="bg-white p-8 rounded-3xl border border-slate-200 shadow-lg"&gt;  
&lt;h3 className="text-2xl font-bold text-darkbg mb-6"&gt;Talk to an advisor&lt;/h3&gt;  
&lt;form action="<https://formspree.io/f/your_form_id>" method="POST" className="grid gap-4"&gt;  
&lt;div className="grid md:grid-cols-2 gap-4"&gt;  
&lt;div&gt;  
&lt;label className="text-sm font-semibold text-darkbg"&gt;Full Name&lt;/label&gt;  
&lt;input type="text" name="name" className="mt-1 w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-primary focus:outline-none" placeholder="Your Name" required /&gt;  
&lt;/div&gt;  
&lt;div&gt;  
&lt;label className="text-sm font-semibold text-darkbg"&gt;Email&lt;/label&gt;  
&lt;input type="email" name="email" className="mt-1 w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-primary focus:outline-none" placeholder="<you@example.com>" required /&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;div className="grid md:grid-cols-2 gap-4"&gt;  
&lt;div&gt;  
&lt;label className="text-sm font-semibold text-darkbg"&gt;Phone&lt;/label&gt;  
&lt;input type="tel" name="phone" className="mt-1 w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-primary focus:outline-none" placeholder="+91-XXXX-XXXXXX" /&gt;  
&lt;/div&gt;  
&lt;div&gt;  
&lt;label className="text-sm font-semibold text-darkbg"&gt;Course Interest&lt;/label&gt;  
&lt;select name="course" className="mt-1 w-full px-4 py-3 rounded-xl border border-slate-300 bg-white focus:border-primary focus:outline-none"&gt;  
&lt;option&gt;AWS Cloud Architect&lt;/option&gt;  
&lt;option&gt;Data Science & ML&lt;/option&gt;  
&lt;option&gt;Cloud & DevOps&lt;/option&gt;  
&lt;option&gt;Cybersecurity&lt;/option&gt;  
&lt;/select&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;div&gt;  
&lt;label className="text-sm font-semibold text-darkbg"&gt;Message&lt;/label&gt;  
&lt;textarea name="message" rows="4" className="mt-1 w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-primary focus:outline-none" placeholder="Tell us about your goals..."&gt;&lt;/textarea&gt;  
&lt;/div&gt;  
&lt;button type="submit" className="w-full py-4 rounded-xl bg-primary text-white font-bold hover:shadow-xl transition"&gt;Send Message&lt;/button&gt;  
&lt;p className="text-xs text-center text-slate-500 mt-2"&gt;We typically reply within 24 hours.&lt;/p&gt;  
&lt;/form&gt;  
&lt;/div&gt;  
<br/>&lt;div className="space-y-6"&gt;  
&lt;div className="bg-slate-50 p-8 rounded-3xl border border-slate-100"&gt;  
&lt;h4 className="text-xl font-bold text-darkbg mb-2"&gt;Batches & Timings&lt;/h4&gt;  
&lt;p className="text-slate-600 mb-4"&gt;Weekday: Mon-Fri, 7-9 PM IST &lt;br /&gt; Weekend: Sat-Sun, 10 AM-1 PM IST&lt;/p&gt;  
&lt;div className="flex flex-wrap gap-2"&gt;  
&lt;span className="bg-white px-3 py-1 rounded-full text-xs font-bold border"&gt;Live Online&lt;/span&gt;  
&lt;span className="bg-white px-3 py-1 rounded-full text-xs font-bold border"&gt;Recordings Access&lt;/span&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;div className="bg-slate-50 p-8 rounded-3xl border border-slate-100"&gt;  
&lt;h4 className="text-xl font-bold text-darkbg mb-4"&gt;Reach Us&lt;/h4&gt;  
&lt;ul className="space-y-3 text-slate-700"&gt;  
&lt;li&gt;&lt;span className="font-bold text-primary"&gt;Email:&lt;/span&gt; <admissions@arinfotek.co.in>&lt;/li&gt;  
&lt;li&gt;&lt;span className="font-bold text-primary"&gt;Phone:&lt;/span&gt; +91-9487107253&lt;/li&gt;  
&lt;li&gt;&lt;span className="font-bold text-primary"&gt;WhatsApp:&lt;/span&gt; +91-9487107253&lt;/li&gt;  
&lt;/ul&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;/section&gt;  
&lt;/&gt;  
);  
}
```

### 10\. Footer.jsx

Configure static linking logic and update the copyright year.

```
export default function Footer() {  
return (  
&lt;footer className="bg-primary text-slate-200 py-12"&gt;  
&lt;div className="max-w-7xl mx-auto px-6 grid md:grid-cols-4 gap-8"&gt;  
&lt;div&gt;  
&lt;div className="flex items-center gap-2 mb-4"&gt;  
&lt;span className="text-2xl font-black text-white"&gt;AR INFOTEK&lt;/span&gt;  
&lt;/div&gt;  
&lt;p className="text-sm text-slate-300"&gt;Practical, mentor-led online IT training to accelerate your career.&lt;/p&gt;  
&lt;/div&gt;  
&lt;div&gt;  
&lt;h5 className="font-bold text-accent mb-4"&gt;Programs&lt;/h5&gt;  
&lt;ul className="space-y-2 text-sm"&gt;  
&lt;li&gt;&lt;a href="#courses" className="hover:text-white"&gt;AWS Architect&lt;/a&gt;&lt;/li&gt;  
&lt;li&gt;&lt;a href="#courses" className="hover:text-white"&gt;Data Science&lt;/a&gt;&lt;/li&gt;  
&lt;li&gt;&lt;a href="#courses" className="hover:text-white"&gt;DevOps&lt;/a&gt;&lt;/li&gt;  
&lt;/ul&gt;  
&lt;/div&gt;  
&lt;div&gt;  
&lt;h5 className="font-bold text-accent mb-4"&gt;Company&lt;/h5&gt;  
&lt;ul className="space-y-2 text-sm"&gt;  
&lt;li&gt;&lt;a href="#why" className="hover:text-white"&gt;Why Us&lt;/a&gt;&lt;/li&gt;  
&lt;li&gt;&lt;a href="#instructors" className="hover:text-white"&gt;Instructors&lt;/a&gt;&lt;/li&gt;  
&lt;li&gt;&lt;a href="#testimonials" className="hover:text-white"&gt;Testimonials&lt;/a&gt;&lt;/li&gt;  
&lt;/ul&gt;  
&lt;/div&gt;  
&lt;div&gt;  
&lt;h5 className="font-bold text-accent mb-4"&gt;Legal&lt;/h5&gt;  
&lt;ul className="space-y-2 text-sm"&gt;  
&lt;li&gt;&lt;a href="#" className="hover:text-white"&gt;Terms&lt;/a&gt;&lt;/li&gt;  
&lt;li&gt;&lt;a href="#" className="hover:text-white"&gt;Privacy&lt;/a&gt;&lt;/li&gt;  
&lt;/ul&gt;  
&lt;/div&gt;  
&lt;/div&gt;  
&lt;div className="text-center text-xs text-slate-400 mt-12 border-t border-white/10 pt-6"&gt;  
© 2026 AR INFOTEK - All rights reserved.  
&lt;/div&gt;  
&lt;/footer&gt;  
);  
}

## Phase 4: Application Assembly

Construct the single-page application structure by rendering all distinct components in the main layout wrapper.

### Assemble App.jsx

Replace the entire contents of src/App.jsx with this sequence. It mirrors the exact flow of the original HTML document.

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
<br/>function App() {  
return (  
&lt;div className="bg-white text-slate-800 antialiased font-sans"&gt;  
&lt;Header /&gt;  
&lt;main&gt;  
&lt;Hero /&gt;  
&lt;Courses /&gt;  
&lt;WhyUs /&gt;  
&lt;InnovationLabs /&gt;  
&lt;Internship /&gt;  
&lt;Pricing /&gt;  
&lt;Testimonials /&gt;  
&lt;Contact /&gt;  
&lt;/main&gt;  
&lt;Footer /&gt;  
&lt;/div&gt;  
);  
}  
<br/>export default App;
```

## Phase 5: Version Control

Execute commands in the terminal to deploy and track the completed codebase.

- Stage all project files:

- git add.

- Commit the changes:

- git commit -m "Complete React conversion of the website"

- Push to the remote repository:

- git push origin main