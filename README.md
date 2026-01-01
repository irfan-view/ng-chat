# Real-time Chat Application (Angular 20 + Supabase)

### Student Information
* **Name:** Ahmad Irfan Bin Muhamad Arif
* **Student ID:** 2024669856
* **Group:** CS2703A
* **Lecturer:** Muhammad Atif Bin Ramlan

### Project Background
This project is a real-time messaging platform built during Lab 10. It utilizes Angular for a responsive UI and Supabase for authentication and real-time database synchronization. Users can sign in, send messages, and see updates instantly without refreshing the page.

### Discussion
The primary objective of this assignment was to develop a functional real-time chat application by integrating Angular for the frontend with Supabase as the backend infrastructure. This project highlights a significant shift in modern web development toward "Backend-as-a-Service" (BaaS) models. By leveraging Supabase, I was able to implement powerful database and authentication tools without the need to manually configure a dedicated server. The core of the application relies on integrating Supabase’s PostgreSQL-based real-time capabilities with Angular’s component-driven architecture, resulting in a platform where users can authenticate securely and exchange messages instantaneously across different sessions.

To achieve this, several core technologies were utilized. Angular provided a highly structured approach through the use of standalone components and services, which ensured efficient state management and code modularity. On the backend, Supabase acted as the backbone, providing a PostgreSQL database for message storage and an integrated Auth system for user management. To ensure a responsive and clean user interface, I utilized Bootstrap. This allowed me to leverage a robust grid system and pre-built components, such as input groups for the messaging area and flexbox utilities to distinguish between sent and received message bubbles, ensuring the app is usable on both mobile and desktop devices.

The development process was not without its technical hurdles. One of the initial challenges involved managing environment variables; securing the SUPABASE_URL and SUPABASE_ANON_KEY required a proper understanding of Angular’s environment-specific configurations to establish a successful connection. Furthermore, implementing the real-time aspect required a shift in logic from traditional HTTP requests to reactive subscriptions. I encountered a bug where multiple subscriptions were created upon component reloads, which I eventually resolved by implementing strict cleanup and unsubscription logic within the component lifecycle hooks. Additionally, managing the UI behavior, specifically ensuring the chat window automatically scrolled to the latest message, required fine-tuning the interaction between the data stream and the Document Object Model (DOM).

Through this assignment, I gained valuable insights into the efficiency of BaaS platforms. I learned that Supabase can significantly reduce development time by providing ready-to-use authentication and database APIs, allowing developers to focus more on the user experience. Working with RxJS Observables and Supabase’s listeners also deepened my understanding of reactive programming, teaching me how to handle data as a continuous stream rather than a static response. Ultimately, this project successfully demonstrated how to bridge a robust frontend framework with a high-performance backend.

### Conclusion
In conclusion, this assignment provided a comprehensive hands-on experience in building a modern, full-stack real-time application. By successfully combining Angular’s powerful frontend capabilities with Supabase’s seamless backend services and Bootstrap’s responsive design, I have developed a platform that is both functional and scalable. The lessons learned regarding state management, real-time data synchronization, and secure authentication are fundamental skills that I can apply to future software development projects. This assignment has not only reinforced my understanding of web frameworks but also demonstrated the practical advantages of using cloud-integrated databases for real-world solutions.


### Setup Instructions
1. Clone the repo: `git clone https://github.com/irfan-view/ng-chat.git`
2. Install dependencies: `npm install`
3. Add Supabase URL and key to `environment.development.ts`.
4. Run the app: `ng serve`