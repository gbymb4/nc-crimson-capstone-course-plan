# Fullstack Web Development Learning Plan    
## Cryptocurrency Education Platform for Thai Teens  
  
**Timeline:** 20-24 weeks (October 2024 - March 2025)    
**Weekly Commitment:** 2-3 hours    
**Target:** Prototype ready by February-March 2025  
  
---  
  
## Phase 1: Foundation & Setup (Weeks 1-4)  
  
### Week 1: Development Environment & Git Basics  
  
**Goals:**    
Set up your dev environment and master version control.  
  
**Resources:**    
- [Git & GitHub Crash Course](https://www.youtube.com/watch?v=RGOj5yH7evk)  
- [VS Code Setup Guide](https://code.visualstudio.com/docs/setup/setup-overview)  
- [Node.js Installation Guide](https://nodejs.org/en/download/)  
  
**Stepped Tasks:**  
  
1. **Install Development Tools**  
   - Download and install [VS Code](https://code.visualstudio.com/).  
   - Open VS Code, then go to Extensions (`Ctrl+Shift+X`) and install:  
     - ES7+ React/Redux/React-Native snippets  
     - Prettier - Code formatter  
     - Auto Rename Tag  
     - Bracket Pair Colorizer  
     - GitLens  
   - Download and install [Node.js](https://nodejs.org/en/download/).  
   - Download and install [Git](https://git-scm.com/).  
   - Open a terminal and verify installations:  
     - `node --version`  
     - `npm --version`  
     - `git --version`  
  
2. **GitHub Setup**  
   - Go to [github.com](https://github.com/) and create an account.  
   - In your GitHub profile, go to Settings > SSH and GPG keys.  
   - Generate an SSH key:  
     - Run: `ssh-keygen -t ed25519 -C "your_email@example.com"`  
     - Copy your public key from `~/.ssh/id_ed25519.pub` and add it on GitHub.  
   - Configure Git locally:  
     - `git config --global user.name "Your Name"`  
     - `git config --global user.email "your.email@example.com"`  
  
3. **Git Fundamentals Practice**  
   - Watch the first 30 minutes of the FreeCodeCamp Git course.  
   - On GitHub, click "New" to create a repository called `git-practice`.  
   - Clone the repo locally:    
     `git clone https://github.com/yourusername/git-practice.git`  
   - In the repo, create a file `index.html` with your name.  
   - Add and commit:    
     `git add .`    
     `git commit -m "Add initial HTML file"`    
     `git push origin main`  
   - Make and commit at least 3 more changes:  
     - Edit the file, add another file, delete a file, and commit each time.  
  
4. **Terminal/Command Line Basics**  
   - Practice:  
     - `ls` (list files)  
     - `cd foldername` (change directory)  
     - `mkdir foldername` (make directory)  
   - Create this project folder structure:  
     ```  
     crypto-education-platform/  
     ├── docs/  
     ├── src/  
     └── README.md  
     ```  
   - Use `cd`, `mkdir`, and `touch README.md` to create these.  
  
5. **Create Main Project Repository**  
   - On GitHub, create a new repository called `crypto-education-thailand`.  
   - Clone it locally.  
   - Add the folder structure above.  
   - Create a `README.md` describing the project and your learning goals.  
   - Commit and push.  
  
**Deliverable:**    
A GitHub repository with README and basic project structure.  
  
---  
  
### Week 2: JavaScript Fundamentals Review  
  
**Goals:**    
Solidify JS knowledge for React/TS.  
  
**Resources:**    
- [JavaScript.info](https://javascript.info/) (Sections 1-6)  
- [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)  
- [JavaScript ES6+ Features](https://www.youtube.com/watch?v=WZQc7RUAg18)  
  
**Stepped Tasks:**  
  
1. **ES6+ Features Deep Dive**  
   - **Arrow Functions:**    
     - Write a normal function, convert to arrow function.  
     - Example:  
       ```js  
       function add(a, b) { return a + b; }  
       const add = (a, b) => a + b;  
       ```  
   - **Destructuring:**    
     - Given `const user = { name: 'Nadia', age: 17, country: 'Thailand' };`  
     - Extract name and country:    
       `const { name, country } = user;`  
   - **Template Literals:**    
     - Replace `"Hello " + name + "!"` with `` `Hello ${name}!` ``  
   - **Modules:**    
     - Create two files.    
       `export const foo = 'bar';` in one,    
       `import { foo } from './foo';` in another.  
  
2. **Array Methods Mastery**  
   - Create an array of crypto objects:  
     ```js  
     const cryptos = [  
       { name: 'Bitcoin', price: 45000, category: 'currency' },  
       { name: 'Ethereum', price: 3000, category: 'platform' },  
       // Add 5 more entries  
     ];  
     ```  
   - Use `.map()` to get names:  
     `cryptos.map(c => c.name);`  
   - Use `.filter()` for price > 5000:  
     `cryptos.filter(c => c.price > 5000);`  
   - Use `.reduce()` for total price:  
     `cryptos.reduce((sum, c) => sum + c.price, 0);`  
   - Chain methods:    
     `cryptos.filter(c => c.price > 1000).map(c => c.name)`  
  
3. **Async Programming Practice**  
   - Create a mock fetch function:  
     ```js  
     function fetchCryptoPrice(name) {  
       return new Promise(resolve => {  
         setTimeout(() => {  
           resolve({ name, price: Math.random() * 50000 });  
         }, 1000);  
       });  
     }  
     ```  
   - Use `.then()`:  
     `fetchCryptoPrice('Bitcoin').then(data => console.log(data));`  
   - Convert to async/await:  
     ```js  
     async function showPrice() {  
       const price = await fetchCryptoPrice('Bitcoin');  
       console.log(price);  
     }  
     showPrice();  
     ```  
   - Use `Promise.all`:  
     ```js  
     const names = ['Bitcoin', 'Ethereum', 'Litecoin'];  
     Promise.all(names.map(fetchCryptoPrice)).then(prices => console.log(prices));  
     ```  
  
4. **freeCodeCamp JavaScript Exercises**  
   - Go to freeCodeCamp's [Basic Algorithm Scripting](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-algorithm-scripting/)  
   - Complete the first 10 challenges.  
   - For each, write your solution in a local folder and commit to your repo.  
  
**Deliverable:**    
10 solved JS challenges in your repo.  
  
---  
  
### Week 3: TypeScript Basics  
  
**Goals:**    
Learn TypeScript’s type system.  
  
**Resources:**    
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)  
- [TypeScript for Beginners](https://www.youtube.com/watch?v=BwuLxPH8IDs)  
- [TypeScript Deep Dive](https://basarat.gitbook.io/typescript/)  
  
**Stepped Tasks:**  
  
1. **TypeScript Setup & Basic Types**  
   - In a terminal, run:  
     ```  
     mkdir typescript-practice  
     cd typescript-practice  
     npm init -y  
     npm install -D typescript @types/node  
     npx tsc --init  
     ```  
   - Create `practice.ts` and define:  
     ```typescript  
     let username: string = "Nadia";  
     let age: number = 17;  
     let isStudent: boolean = true;  
     let hobbies: string[] = ["coding", "crypto research"];  
     ```  
   - Compile and run:  
     ```  
     npx tsc practice.ts  
     node practice.js  
     ```  
  
2. **Objects and Interfaces**  
   - Define interfaces:  
     ```typescript  
     interface User {  
       id: number;  
       name: string;  
       email: string;  
       country: string;  
       completedQuizzes: number[];  
     }  
     interface Quiz { ... }  
     interface Question { ... }  
     ```  
   - Create sample data objects.  
   - Add optional (`?`) and readonly properties.  
  
3. **Functions and Type Safety**  
   - Convert JS functions to TS:  
     ```typescript  
     function calculatePortfolioValue(  
       holdings: { coin: string; amount: number; price: number }[]  
     ): number {  
       return holdings.reduce((total, holding) =>  
         total + (holding.amount * holding.price), 0  
       );  
     }  
     ```  
   - Add a quiz answer checker:  
     ```typescript  
     const checkQuizAnswer = (userAnswer: number, correctAnswer: number): boolean =>  
       userAnswer === correctAnswer;  
     ```  
  
4. **Union Types and Generics Basics**  
   - Define union types:  
     ```typescript  
     type CryptoCategory = 'currency' | 'platform' | 'defi' | 'nft';  
     type QuizResult = 'correct' | 'incorrect' | 'partial';  
     ```  
   - Write a generic function:  
     ```typescript  
     function getRandomItem<T>(items: T[]): T {  
       return items[Math.floor(Math.random() * items.length)];  
     }  
     ```  
  
5. **Convert JavaScript Project**  
   - Take your Week 2 crypto data code.  
   - Add TypeScript types everywhere.  
   - Fix errors, document differences.  
  
**Deliverable:**    
TypeScript practice project with correct typing.  
  
---  
  
### Week 4: React Fundamentals  
  
**Goals:**    
Master React’s component model.  
  
**Resources:**    
- [React Official Tutorial](https://react.dev/learn)  
- [React Course for Beginners](https://www.youtube.com/watch?v=bMknfKXIFA8)  
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)  
  
**Stepped Tasks:**  
  
1. **React Project Setup**  
   - In terminal:  
     ```  
     npx create-react-app crypto-quiz --template typescript  
     cd crypto-quiz  
     npm start  
     ```  
   - Review folder structure, remove default content.  
  
2. **Your First Components**  
   - Create `components` folder in `src`.  
   - Build a `Header` component:  
     ```typescript  
     interface HeaderProps { title: string; subtitle?: string; }  
     const Header: React.FC<HeaderProps> = ({ title, subtitle }) => (  
       <header>  
         <h1>{title}</h1>  
         {subtitle && <p>{subtitle}</p>}  
       </header>  
     );  
     ```  
   - Build a `QuestionCard` component.  
  
3. **State Management with useState**  
   - In your quiz component:  
     ```typescript  
     const [currentQuestion, setCurrentQuestion] = useState(0);  
     const [score, setScore] = useState(0);  
     const [selectedAnswer, setSelectedAnswer] = useState<number | null>(null);  
     ```  
   - Display questions, track answers, show buttons for navigation.  
  
4. **Event Handling and Forms**  
   - Create a registration form:  
     ```typescript  
     const [formData, setFormData] = useState({ name: '', email: '', country: 'Thailand' });  
     const handleInputChange = (e: React.ChangeEvent<HTMLInputElement>) => {  
       setFormData({ ...formData, [e.target.name]: e.target.value });  
     };  
     ```  
   - Add validation and handle submit.  
  
5. **useEffect for Side Effects**  
   - Add a timer:  
     ```typescript  
     const [timeLeft, setTimeLeft] = useState(60);  
     useEffect(() => {  
       if (timeLeft > 0) {  
         const timer = setTimeout(() => setTimeLeft(timeLeft - 1), 1000);  
         return () => clearTimeout(timer);  
       }  
     }, [timeLeft]);  
     ```  
   - Load quiz data on mount.  
  
6. **Build Complete Quiz App**  
   - Integrate all components.  
   - Use sample quiz questions (see plan for examples).  
   - Style with basic CSS.  
   - Deploy to GitHub Pages or Netlify.  
  
**Deliverable:**    
A working React+TypeScript quiz app.  
  
---  
  
## Phase 2: Core Development Skills (Weeks 5-12)  
  
### Week 5-6: Advanced React & State Management  
  
**Goals:**    
Deepen React knowledge, build reusable UI.  
  
**Resources:**    
- [React Hooks Documentation](https://react.dev/reference/react)  
- [Custom Hooks Guide](https://react.dev/learn/reusing-logic-with-custom-hooks)  
- [React Patterns](https://reactpatterns.com/)  
  
**Stepped Tasks:**  
  
#### Week 5  
  
1. **Advanced Hooks Deep Dive**  
   - Implement `useReducer` for quiz state:  
     ```typescript  
     interface QuizState { ... }  
     type QuizAction = { ... }  
     const quizReducer = (state: QuizState, action: QuizAction): QuizState => { ... }  
     const [state, dispatch] = useReducer(quizReducer, initialState);  
     ```  
   - Create a global `UserContext` for auth state and a `ThemeContext` for light/dark mode:  
     ```typescript  
     const UserContext = React.createContext(null);  
     const ThemeContext = React.createContext({ isDark: false, toggleTheme: () => {} });  
     ```  
   - Use `useContext` in components to access context values.  
  
2. **Performance Optimization**  
   - Use `useMemo` for expensive calculations:  
     ```typescript  
     const stats = useMemo(() => calculateStats(userAnswers), [userAnswers]);  
     ```  
   - Use `useCallback` for stable functions:  
     ```typescript  
     const handleAnswer = useCallback((id, answer) => { ... }, []);  
     ```  
   - Profile app with React DevTools Profiler.  
  
#### Week 6  
  
3. **Custom Hooks Creation**  
   - Build `useLocalStorage`, `useQuizProgress`, `useTheme`, and `useFetch` hooks.  
     ```typescript  
     function useLocalStorage<T>(key: string, initialValue: T) { ... }  
     function useQuizProgress() { ... }  
     function useTheme() { ... }  
     function useFetch<T>(url: string) { ... }  
     ```  
   - Use these hooks in your quiz and settings components.  
  
4. **Component Composition Patterns**  
   - Implement compound component pattern:  
     ```typescript  
     const Quiz = ({ children }) => <div>{children}</div>;  
     Quiz.Header = QuizHeader; Quiz.Question = QuizQuestion; ...  
     ```  
   - Try render props pattern for flexible UI logic.  
  
5. **Form Handling & Validation**  
   - Install `react-hook-form`: `npm install react-hook-form`  
   - Create registration form:  
     ```typescript  
     const { register, handleSubmit, formState: { errors } } = useForm<FormData>();  
     ```  
   - Add validation rules:  
     - Name: required  
     - Email: regex for Thai/intl emails  
     - Phone: regex for Thai numbers  
  
6. **Build Reusable Component Library**  
   - Create Button, Input, Card, Modal, ProgressBar, Badge components.  
   - Place each in a dedicated folder in `src/components/ui/`.  
   - Document props and usage for each.  
  
**Deliverable:**    
UI component library for quizzes and forms.  
  
---  
  
### Week 7-8: Next.js Fundamentals  
  
**Goals:**    
Learn Next.js fullstack framework.  
  
**Resources:**    
- [Next.js Official Tutorial](https://nextjs.org/learn)  
- [Next.js 13+ App Router](https://nextjs.org/docs/app)  
- [Next.js with TypeScript](https://nextjs.org/docs/basic-features/typescript)  
  
**Stepped Tasks:**  
  
#### Week 7  
  
1. **Next.js Project Setup**  
   - Run:  
     ```  
     npx create-next-app@latest crypto-education-platform --typescript --tailwind --eslint --app  
     cd crypto-education-platform  
     npm run dev  
     ```  
   - Review `app/` router structure.  
  
2. **File-Based Routing**  
   - Create pages:  
     - `/` (Homepage)  
     - `/about`  
     - `/quiz`, `/quiz/[id]`, `/quiz/[id]/results`  
     - `/learn`, `/learn/[topic]`  
     - `/profile`  
   - Use `<Link href="/about">About</Link>` for navigation.  
  
3. **Layouts and Templates**  
   - Build root layout in `app/layout.tsx`.  
   - Make layouts for quiz and profile sections.  
  
#### Week 8  
  
4. **Server vs Client Components**  
   - Use server components for static content (default).  
   - Add `'use client'` for interactive components.  
  
5. **API Routes and Server Actions**  
   - In `app/api`, create endpoints for quizzes, attempts, users.  
   - Write GET, POST, PUT handlers in each route file.  
  
6. **Image Optimization and Assets**  
   - Use `next/image` for images.  
   - Add sample icons and flags to `public/`.  
  
7. **Loading States and Error Handling**  
   - Add `loading.tsx` and `error.tsx` files to pages.  
  
8. **SEO and Metadata**  
   - Add `generateMetadata` function to major pages.  
  
**Deliverable:**    
Next.js app with routing, layouts, API routes, and optimized images.  
  
---  
  
### Week 9-10: Styling & UI Design  
  
**Goals:**    
Modern, responsive, accessible UI.  
  
**Resources:**    
- [Tailwind CSS Docs](https://tailwindcss.com/docs)  
- [CSS Grid & Flexbox Guide](https://css-tricks.com/snippets/css/complete-guide-grid/)  
- [Headless UI Components](https://headlessui.com/)  
- [Radix UI Primitives](https://www.radix-ui.com/)  
  
**Stepped Tasks:**  
  
#### Week 9  
  
1. **Tailwind CSS Setup and Fundamentals**  
   - Confirm Tailwind is installed.  
   - Practice with utility classes:    
     - Spacing: `p-4`, `m-2`  
     - Colors: `bg-blue-500`, `text-white`  
     - Typography: `text-lg`, `font-semibold`  
     - Layout: `flex`, `grid`  
   - Refactor basic components to use Tailwind.  
  
2. **Responsive Design with Tailwind**  
   - Use breakpoints: `md:`, `lg:`  
   - Design mobile-first UI.  
   - Test with Chrome DevTools and on your phone.  
  
3. **Component Styling Patterns**  
   - Create Button variants:  
     ```typescript  
     const buttonStyles = { primary: "...", secondary: "...", danger: "..." };  
     ```  
   - Make size variants for buttons.  
  
#### Week 10  
  
4. **Quiz Interface Design**  
   - Build visually appealing question cards.  
   - Use accessible button patterns (`aria-label`, focus states).  
  
5. **Dark Mode Implementation**  
   - Set `darkMode: 'class'` in `tailwind.config.js`.  
   - Create a Theme context/hook to toggle dark mode.  
   - Add a toggle button in the navbar.  
   - Apply dark mode styles in main layout.  
  
6. **Headless UI Components**  
   - Install Headless UI: `npm install @headlessui/react`  
   - Build a modal for quiz results using `<Dialog />` and `<Transition />`.  
  
7. **Animation and Micro-interactions**  
   - Add Tailwind transitions for hover, focus.  
   - Build a loading spinner with Tailwind's animate-spin.  
   - Create subtle hover and focus effects.  
  
8. **Thai Language and Cultural Design**  
   - Import Thai-supporting font in CSS:  
     ```  
     @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+Thai:wght@300;400;500;600;700&display=swap');  
     ```  
   - Use Thai flag colors for accents.  
   - Ensure all text can be rendered in Thai.  
  
**Deliverable:**    
A styled, accessible, culturally relevant UI mockup.  
  
---  
  
### Week 11-12: Database Design & Prisma  
  
**Goals:**    
Database schema, ORM, validation, and seed data.  
  
**Resources:**    
- [Database Design Basics](https://www.lucidchart.com/pages/database-diagram/database-design)  
- [Prisma Docs](https://www.prisma.io/docs)  
- [Prisma with Next.js](https://www.prisma.io/docs/getting-started/setup-prisma/add-to-existing-project/relational-databases/nextjs)  
- [PostgreSQL Tutorial](https://www.postgresqltutorial.com/)  
  
**Stepped Tasks:**  
  
#### Week 11  
  
1. **Database Design Planning**  
   - Draw ER diagram (Users, Quizzes, Questions, Attempts).  
   - List fields for each table.  
   - Decide on relationships (e.g., one user has many quiz attempts).  
  
2. **PostgreSQL Setup**  
   - Option A: Install locally, create database:    
     `createdb crypto_education`  
   - Option B (Recommended):    
     - Sign up at [Railway](https://railway.app/) or [Supabase](https://supabase.com/).  
     - Create PostgreSQL database.  
     - Copy connection string to your `.env.local`:  
       ```  
       DATABASE_URL="postgresql://username:password@host:port/dbname"  
       ```  
  
3. **Prisma Setup and Configuration**  
   - Install Prisma:  
     ```  
     npm install prisma @prisma/client  
     npx prisma init  
     ```  
   - Edit `prisma/schema.prisma`:  
     - Define models for User, Quiz, Question, QuizAttempt.  
     - Use enums for difficulty.  
     - Add relations and field types.  
  
#### Week 12  
  
4. **Migrations and Prisma Client**  
   - Generate migration:  
     ```  
     npx prisma migrate dev --name init  
     ```  
   - Generate client:  
     ```  
     npx prisma generate  
     ```  
   - Create `lib/prisma.ts` for Next.js:  
     ```typescript  
     import { PrismaClient } from '@prisma/client'  
     export const prisma = global.prisma || new PrismaClient()  
     if (process.env.NODE_ENV !== 'production') global.prisma = prisma  
     ```  
  
5. **CRUD Operations Practice**  
   - Write functions in `lib/quiz-queries.ts`:  
     - `createQuiz(data)`  
     - `getQuizWithQuestions(quizId)`  
     - `createQuizAttempt(data)`  
     - `getUserQuizHistory(userId)`  
   - Use these functions in API routes.  
  
6. **Database Seeding**  
   - Create `prisma/seed.ts`.  
   - Add sample quizzes:  
     - Bitcoin Fundamentals  
     - Thai Regulations  
   - Run:  
     ```  
     npx prisma db seed  
     ```  
  
7. **Prisma Studio and Database Inspection**  
   - Start Prisma Studio:  
     ```  
     npx prisma studio  
     ```  
   - Explore tables, add/edit records manually.  
  
8. **Error Handling and Validation**  
   - Install Zod: `npm install zod`  
   - Create validation schemas:  
     ```typescript  
     import { z } from 'zod'  
     export const createQuizSchema = z.object({ ... })  
     export const quizAttemptSchema = z.object({ ... })  
     ```  
   - Use schemas to validate all API inputs.  
  
**Deliverable:**    
- Database schema, seeded data    
- CRUD utilities    
- Prisma Studio exploration    
- Validation schemas  
  
**Extra Resource:**    
- [Prisma Data Modeling Guide](https://www.prisma.io/docs/concepts/components/prisma-schema/data-model)  
  
---  
  
## Phase 3: Backend Development (Weeks 13-16)  
  
### Week 13-14: API Development with Next.js  
  
**Goals:**    
RESTful APIs for quizzes, users, and progress.  
  
**Resources:**    
- [Next.js API Routes Docs](https://nextjs.org/docs/api-routes/introduction)  
- [RESTful API Design](https://restfulapi.net/)  
- [HTTP Status Codes](https://httpstatuses.com/)  
  
**Stepped Tasks:**  
  
#### Week 13  
  
1. **API Route Structure Setup**  
   - In `app/api`, organize endpoints:  
     ```  
     quizzes/  
       route.ts (GET all, POST new)  
       [id]/route.ts (GET specific, PUT update)  
       [id]/questions/route.ts (GET questions)  
       [id]/attempts/route.ts (POST attempt)  
     users/  
       [id]/route.ts (GET user, PUT update)  
       [id]/history/route.ts (GET user history)  
     auth/  
       register/route.ts (POST register)  
       login/route.ts (POST login)  
     ```  
  
2. **Quiz API Endpoints**  
   - Implement GET `/api/quizzes`:  
     - Fetch all published quizzes, filter by difficulty/category.  
     - Return selected fields.  
   - Implement POST `/api/quizzes`:  
     - Validate with Zod.  
     - Create and store quiz.  
     - Return new quiz.  
  
   - Implement GET `/api/quizzes/[id]`:  
     - Fetch quiz with ordered questions.  
     - Exclude correct answers in response.  
  
#### Week 14  
  
3. **Quiz Submission API**  
   - Implement POST `/api/quizzes/[id]/attempts`:  
     - Parse request, validate data.  
     - Fetch quiz and correct answers.  
     - Grade answers, calculate score.  
     - Save attempt with results.  
     - Return detailed feedback.  
  
4. **User Progress API**  
   - Implement GET `/api/users/[id]/history`:  
     - Fetch quiz attempts for user.  
     - Include quiz info for each attempt.  
     - Aggregate stats: average score, best score, attempt count.  
  
5. **Error Handling Middleware**  
   - Create `lib/api-utils.ts`:  
     - Centralize Zod error responses.  
     - Handle not found, server errors, validation failures.  
  
6. **API Testing with Postman/Thunder Client**  
   - Install [Thunder Client](https://marketplace.visualstudio.com/items?itemName=rangav.vscode-thunder-client) in VS Code.  
   - Create requests for:  
     - GET quizzes  
     - GET quiz by ID  
     - POST quiz attempt  
     - GET user history  
   - Test endpoints, check error handling.  
  
**Deliverable:**    
All API endpoints tested and validated.  
  
---  
  
### Week 15-16: Authentication & Security  
  
**Goals:**    
Implement robust user authentication and security measures.  
  
**Resources:**    
- [NextAuth.js Documentation](https://next-auth.js.org/)  
- [Authentication Best Practices](https://auth0.com/blog/a-look-at-the-latest-draft-for-oauth-2-security-best-practices/)  
- [Web Security Fundamentals](https://developer.mozilla.org/en-US/docs/Web/Security)  
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)  
  
**Stepped Tasks:**  
  
#### Week 15  
  
1. **Set Up NextAuth.js**  
   - Install: `npm install next-auth`  
   - In `app/api/auth/[...nextauth]/route.ts`, set up NextAuth.  
   - Choose providers:  
     - Credentials (email/password)  
     - Optionally, Google, Facebook  
   - Add database adapter to link users.  
  
2. **User Registration & Login**  
   - Create `/api/auth/register` endpoint:  
     - Validate email/password input with Zod.  
     - Hash password with bcrypt (`npm install bcryptjs`).  
     - Store user in database.  
     - Return success or validation errors.  
   - Create `/api/auth/login` endpoint:  
     - Validate credentials.  
     - On success, create session/JWT.  
  
3. **Protected Routes**  
   - In API endpoints and pages, use NextAuth’s `getServerSession` to check authentication.  
   - If not authenticated, return 401 or redirect to login.  
  
4. **Session & JWT Management**  
   - Configure JWT in NextAuth options:  
     - Set expiration, issuer, signing key in `.env.local`.  
     - Store minimal info in JWT/session.  
   - Secure cookies:  
     - Set `httpOnly`, `secure`, `sameSite: 'lax'`.  
  
#### Week 16  
  
5. **CSRF Protection**  
   - Confirm NextAuth enables CSRF automatically on forms.  
   - For any custom POST endpoints, ensure CSRF tokens are validated.  
  
6. **Input Validation Everywhere**  
   - Use Zod schemas in all registration/login/quiz attempt endpoints.  
  
7. **Password Storage**  
   - Always hash passwords before storing.  
   - Never log or display plaintext passwords.  
  
8. **Rate Limiting**  
   - Add middleware for rate limiting on login/register endpoints (see [Next.js Rate Limiting Guide](https://vercel.com/guides/how-to-rate-limit-apis-on-vercel)).  
  
9. **CORS Headers**  
   - If your API will be consumed externally, configure CORS to allow only trusted domains.  
  
10. **Security Testing**  
    - Try accessing protected endpoints as unauthenticated user (should fail).  
    - Test login/logout flow.  
    - Test password reset (optional, advanced).  
    - Review cookies/session in browser DevTools.  
  
11. **User Profile & Session UI**  
    - Create profile page showing user info and quiz history.  
    - Add login/logout buttons in navigation.  
    - Show session status ("Logged in as Nadia") in header.  
  
12. **Security Checklist**  
    - Review [OWASP Top 10](https://owasp.org/www-project-top-ten/) and NextAuth security docs.  
    - Ensure all sensitive actions are protected.  
    - Document security practices in README.  
  
**Deliverable:**    
- Secure authentication system    
- All protected endpoints validated    
- Security best practices followed and documented  
  
---  
  
## Phase 4: Advanced Features & Integration (Weeks 17-20)  
  
### Week 17-18: AI Integration & Advanced Features  
  
**Goals:**    
Personalized feedback, AI-powered features.  
  
**Resources:**    
- [OpenAI API Docs](https://platform.openai.com/docs)  
- [Vercel AI SDK](https://sdk.vercel.ai/docs)  
- [Building AI-Powered Apps](https://www.youtube.com/watch?v=ffcjkd7XWws)  
  
**Stepped Tasks:**  
  
1. **OpenAI API Integration**  
   - Sign up for OpenAI, get API key.  
   - Install SDK: `npm install openai`  
   - Create a utility to send quiz results for feedback:  
     ```typescript  
     import { OpenAI } from 'openai';  
     const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });  
     const response = await openai.chat.completions.create({ ... });  
     ```  
   - Integrate feedback into quiz results modal.  
  
2. **AI Chatbot**  
   - Create a chat UI component.  
   - On user message, send to OpenAI API.  
   - Display AI response.  
   - Optionally, fine-tune for Thai language/context.  
  
3. **Adaptive Quiz Difficulty**  
   - Track user’s performance.  
   - Suggest easier/harder quizzes based on results.  
   - Use analytics dashboard to visualize progress.  
  
4. **Analytics Dashboard**  
   - Collect stats: number of quizzes, average score, streaks.  
   - Display in user profile.  
  
**Deliverable:**    
AI-powered quiz feedback and chatbot.  
  
---  
  
### Week 19-20: Testing & Quality Assurance  
  
**Goals:**    
Code reliability, test coverage.  
  
**Resources:**    
- [Jest Docs](https://jestjs.io/docs/getting-started)  
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro)  
- [Cypress E2E Testing](https://docs.cypress.io/)  
- [ESLint & Prettier Setup](https://prettier.io/docs/en/install.html)  
  
**Stepped Tasks:**  
  
1. **Unit Tests**  
   - Install Jest: `npm install --save-dev jest`  
   - Write tests for utility functions (grading, validation).  
   - Run: `npm test`  
  
2. **Component Tests**  
   - Install React Testing Library: `npm install --save-dev @testing-library/react`  
   - Test quiz components for rendering, user interaction.  
  
3. **End-to-End Tests**  
   - Install Cypress: `npm install --save-dev cypress`  
   - Write tests simulating quiz taking, registration, login.  
  
4. **Linting and Code Style**  
   - Install ESLint and Prettier:    
     `npm install --save-dev eslint prettier`  
   - Configure rules, run `npx eslint .` and `npx prettier --check .`  
  
5. **Pre-commit Hooks**  
   - Install Husky: `npm install --save-dev husky`  
   - Set up hooks to run tests and lint before commit.  
  
**Deliverable:**    
Test suite with good coverage, code style enforced.  
  
---  
  
## Phase 5: Deployment & Launch (Weeks 21-24)  
  
### Week 21-22: Cloud Deployment  
  
**Goals:**    
Production deployment, CI/CD.  
  
**Resources:**    
- [Railway Deployment Guide](https://docs.railway.app/)  
- [Vercel Deployment](https://vercel.com/docs)  
- [12-Factor Config](https://12factor.net/config)  
- [Database Migration in Production](https://www.prisma.io/docs/guides/database/production-troubleshooting)  
  
**Stepped Tasks:**  
  
1. **Production Database Setup**  
   - Create a production database on Railway/Supabase.  
   - Update `.env.production` with new DATABASE_URL.  
  
2. **Configure Environment Variables**  
   - Add all secrets (API keys, NextAuth secrets) to environment variables.  
  
3. **Deploy to Railway or Vercel**  
   - Connect GitHub repo to Railway/Vercel.  
   - Deploy main branch.  
  
4. **CI/CD Pipeline**  
   - Set up GitHub Actions workflow for tests/linting/deployment.  
  
5. **Custom Domain**  
   - Purchase a domain.  
   - Set DNS to point to Vercel/Railway.  
   - Enable HTTPS.  
  
**Deliverable:**    
Live, production-ready app.  
  
---  
  
### Week 23-24: Monitoring & Optimization  
  
**Goals:**    
Performance, analytics, error monitoring.  
  
**Resources:**    
- [Web Vitals](https://web.dev/vitals/)  
- [Next.js Performance Optimization](https://nextjs.org/docs/advanced-features/measuring-performance)  
- [Sentry for Next.js](https://docs.sentry.io/platforms/javascript/guides/nextjs/)  
  
**Stepped Tasks:**  
  
1. **Error Monitoring**  
   - Sign up for Sentry.  
   - Install SDK: `npm install @sentry/nextjs`  
   - Configure in Next.js according to docs.  
  
2. **Optimize Images and Bundle**  
   - Use `next/image` for all images.  
   - Analyze bundle with `next build`.  
  
3. **Caching Strategies**  
   - Enable server-side caching for API endpoints.  
   - Configure CDN settings if available.  
  
4. **Analytics Tracking**  
   - Add analytics (Plausible, Google Analytics).  
   - Track page views, quiz completions.  
  
5. **Performance Testing**  
   - Use Chrome Lighthouse to test performance.  
   - Address issues (slow images, large JS).  
  
**Deliverable:**    
Production-ready, optimized, monitored application.  
  
---  
  
## Monthly Milestones & Check-ins  
  
- **Month 1:** Foundation complete  
- **Month 2:** Core skills mastered  
- **Month 3:** Database & backend working  
- **Month 4:** Security & authentication solid  
- **Month 5:** AI features & testing done  
- **Month 6:** Deployed and ready for users  
  
---  
  
## Additional Resources  
  
- Thai Crypto Research: [Bank of Thailand](https://www.bot.or.th/), [Thai SEC](https://www.sec.or.th/)  
- Project Management: [GitHub Project Boards](https://docs.github.com/en/issues/organizing-your-work-with-project-boards), [Notion](https://www.notion.so/)  
- Community: [React Discord](https://discord.com/invite/react), [TypeScript Discord](https://discord.com/invite/typescript), [Stack Overflow](https://stackoverflow.com/), [Dev.to](https://dev.to/)  
  
---  
  
## Success Metrics  
  
By March 2025:  
- Fully functional crypto education website  
- Secure authentication & progress tracking  
- AI-powered feedback  
- Responsive, mobile-first design  
- Thai-specific content  
- Deployed online, monitored, and documented  
  
---  
  
**How to Use This Plan:**    
- Each step is actionable and can be checked off.  
- If you get stuck, use the resources or ask for more detail on any section.  
- Document your learning and adjust the pace as needed.  
