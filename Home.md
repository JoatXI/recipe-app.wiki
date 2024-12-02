THE GROUP RECIPE APPLICATION REPORT

Group Members:
Adetunji Adedosu, Antonio Leone, Ben Fenwick, Merle Gierling, Omoohwo Ohwoduadjeke
GitHub Repository:
https://github.com/JoatXI/recipe-app
Deployed Application:
https://recipe-demo-cvgefqcshhbmf4dy.ukwest-01.azurewebsites.net/

Introduction
The recipe-sharing Web Application project was executed collaboratively by the team, focusing on designing, developing, and deploying a platform that allows users to share and explore various recipes. The application was built using Node.js and Express.js for the backend, with an SQLite database for data storage. The project highlights the team's ability to apply DevOps principles to streamline development and deployment processes.

Key Features:
User Authentication: Secure registration and login functionality.
Recipe Management: Registered Users can upload, comment, and view recipes.
Comments and Reviews: Interactive features for engaging with shared recipes with logged in Users being able to like and comment on various recipes.

Outcomes:
•	Technical Skills Development: The team showcased expertise in backend development, database management, and DevOps tools like GitHub Actions, Azure WebApps, and CI/CD pipelines.
•	Collaboration: Successful teamwork to divide tasks, integrate features, and resolve issues collectively.
•	Robust Deployment Pipeline: A reliable workflow that ensures high-quality application delivery with minimal downtime.
•	Functional Application: A working web platform that meets the objectives of the recipe-sharing application while demonstrating industry-standard development and deployment practices.
This project highlights the team's ability to integrate development and operations seamlessly, delivering a polished application while adhering to modern DevOps methodologies.

Project Management
Effective project management was key to ensuring the success of the project. Several strategic decisions were made to streamline development, encourage collaboration, and achieve the project's goals on time.
1. Defining Clear Roles and Responsibilities Using Kanban on GitHub
Each team member was assigned specific roles based on their strengths and expertise, such as frontend development, backend development, DevOps pipeline management, and database integration.
This ensured that all aspects of the project received adequate attention and allowed each team member to focus on their area of expertise. It also reduced overlap and confusion, improving overall efficiency.
 
(The Project Kanban Board on GitHub)

2. Agile Development Approach
The project was executed in iterative sprints, with milestones set for key deliverables like API Implementation, recipe user management features, and deployment.
The Agile approach allowed the team to adapt to feedback and address issues incrementally, ensuring continuous progress. Regular stand-ups and reviews helped identify blockers early and keep the project on track.
3. Use of Version Control with GitHub
GitHub was used as the central platform for version control, issue tracking, and collaboration.
GitHub provided transparency and traceability for code changes. Features like branches and pull requests enabled collaborative development while minimizing the risk of conflicts which each group member working on their assigned responsibility on different branches.
4. Use of Branching Strategy
Rule: Each team member worked on a dedicated branch for their assigned tasks or features, such as API implementation, User Authentication, or database schema. The master branch was reserved for stable, production-ready code.
Justification:
•	Isolated branches allowed team members to work independently without affecting the main codebase.
•	This approach reduced the risk of conflicts and enabled parallel development of multiple features.
•	Each branch was specific to a task or feature, making it easier to track progress and review changes.
5. Pull Request (PR) Workflow
Rule: To merge changes into the master branch, team members were required to open a pull request(PR). The PR included a description of the changes, linked issues (if applicable), and highlighted any areas that needed attention.
Justification:
•	Pull requests created a clear process for code integration, ensuring all changes were reviewed and tested before merging.
•	They provided a platform for discussion, allowing team members to provide feedback or suggest improvements.
6. Code Review Process
Rule: Merging a pull request required approval from:
•	The repository owner (acting as the project lead).
•	At least one additional group member who reviewed the code.
Justification:
•	This review system ensured that all changes adhered to coding standards, functionality requirements, and security best practices.
•	Requiring reviews from multiple team members fostered collaboration and knowledge sharing, as everyone became familiar with different parts of the application.
•	Code reviews helped catch potential bugs or errors before they were integrated into the master branch.
7. Protected Branch Rules
Rule: The master branch was configured with the following protections:
•	Direct pushes to the master branch were disabled.
•	Pull requests required at least two approving reviews before merging.
Justification:
•	Protected branches ensured the stability of the master branch by preventing unauthorized changes or accidental overwrites.
•	CI checks validated the code with automated tests, ensuring that it met the application’s functional and performance requirements.
 
(GitHub Repository RuleSets)
8. Regular Team Meetings and Communication
Weekly meetings were conducted to review progress, assign tasks, and resolve issues. Microsoft Teams and Kanban was used for communication and task management.
The project management decisions emphasized collaboration, efficiency, and adapting to modern software development practices. By leveraging Agile methodologies, DevOps principles, and effective communication tools, the team was able to deliver a functional, scalable, and high-quality application within the set timeframe. These decisions not only facilitated the success of the project but also enhanced the team's skills in managing complex software development workflows.

DevOps Workflow
The DevOps workflow for the application ensures a streamlined process for continuous integration, testing, and deployment. This approach automates key tasks which includes dependency installation, testing, artifact creation, and deployment, making the system robust, efficient, and scalable. The goal was to achieve a reliable deployment process that integrates quality assurance steps while reducing manual effort.

1. Workflow Overview
The workflow is divided into two primary stages:
Build Job: This prepares the application by installing dependencies, running tests, and creating deployment artifacts.
Deploy Job: Handles deploying the application to the Azure WebApp service.
Having two workflow jobs ensures modularity, allowing failures in the build phase to halt deployment, therefore protecting the production environment from untested code.

2. Tools and Techniques Used
The workflow leverages the following tools and techniques:
GitHub Actions: Provides a platform for defining and running workflows directly from the code repository.
Node.js Setup: Uses actions/setup-node to install and cache the appropriate Node.js version for consistent builds.
Azure WebApps Deployment Action: Automates deployment to Azure with azure/webapps-deploy@v2, ensuring quick integration with the cloud platform.
Environment Variables: Configures critical paths and settings dynamically through environment variables for better maintainability.

3. Justification for the Workflow Steps
BUILD STAGE:
Prepares the application by installing dependencies, running tests, and creating a deployment artifact.
Step: Checkout Code (actions/checkout)
This ensures the latest commits from the master branch is used for the build process.
Step: Set Up Node.js (actions/setup-node)
Justification: Configures the exact version of Node.js required by the application, ensuring compatibility across environments.
Step: Install, Build, and Test
Install Dependencies: Installs the required npm dependencies to ensure all packages are available.
Build (npm run build): Prepares the application.
Test (npm run test): Ensures quality by verifying application functionality through automated tests.
Step: Upload Artifact (actions/upload-artifact)
This stores the artifact for use in the subsequent deployment job, decoupling build and deployment processes.
 
(CICD workflow YAML file)

DEPLOY STAGE:
Objective: Deploys the application to the Azure WebApp and ensure the database is available on the server.
Step: Download Artifact (actions/download-artifact)
This fetches the build artifact from the build job for deployment, maintaining a clean separation of responsibilities.
Step: Deploy to Azure WebApp (azure/webapps-deploy)
Automates the deployment to Azure App Service, enabling fast and reliable delivery to production.
 
(Azure WebApp Deployment Centre)
4. Challenges Addressed
Deployment Failures
The needs: build dependency ensures that deployment only occurs after the build and tests pass, reducing the risk of failures in production.

Compatibility
The use of actions/setup-node ensures the application is tested and built against a consistent Node.js version, minimizing compatibility issues.
This workflow implements best practices for DevOps automation, providing a robust pipeline for continuous integration and deployment. By integrating testing, artifact management, and database handling into the deployment process, it ensures the Recipe Application is delivered reliably and efficiently to the production environment.

Reflection on the Development Process
The Recipe Sharing Web Application project was a significant learning experience for everyone on the team. It challenged us to apply DevOps principles, develop a functional web application, and collaborate effectively in a group setting. While the project achieved its primary goals, the journey was not without its challenges, and there are many lessons to take away.
What Went Well:
•	Team Collaboration and Communication
One of the strongest aspects of the project was our teamwork. By leveraging GitHub as our version control system and enforcing structured repository rules, we were able to collaborate effectively. Constant communication via Microsoft Teams and the project kanban board ensured that everyone stayed on track and issues were addressed promptly.
•	Adoption of DevOps Practices
Implementing a CI/CD pipeline was a highlight of this project. It allowed us to automate testing, build processes, and deployment, ensuring that our application remained functional and stable throughout development. This not only saved time but also improved the reliability of our releases.
•	Learning Opportunities
Each team member had the chance to expand their knowledge in different areas. Some of us gained hands-on experience with GitHub Actions for CI/CD, while others improved their skills in database management, API development, or front-end design.
Challenges Faced:
•	Time Management
Balancing this project with other academic and personal commitments proved to be difficult. Some tasks took longer than expected, which occasionally caused delays in the workflow. While we had an initial timeline, we realized the need for more detailed task breakdowns and contingency plans.
•	Technical Barriers
Not all team members were equally experienced in the tools and technologies we used, such as Azure Web Apps and SQLite. This created a learning curve that slowed progress at times. Additionally, debugging deployment errors, such as database file paths, required extra effort and troubleshooting.
•	Code Integration Issues
Despite having a structured branching strategy, occasional merge conflicts and integration issues arose when multiple team members worked on overlapping features. Resolving these conflicts highlighted the importance of communication and careful planning.
•	Limited Testing
While we implemented unit tests and integrated CI workflows, there were gaps in end-to-end testing. Due to time constraints, we couldn’t thoroughly test the application for all edge cases, which could have impacted the overall user experience in a production environment.
Lessons Learned
•	The Importance of Planning
Having a clear and detailed project plan is critical. In hindsight, allocating more time to planning and breaking tasks into smaller milestones would have helped us manage time better and avoid last-minute stress.
•	Value of Communication
Effective communication was key to our success. Regular check-ins and feedback loops ensured that everyone was aligned, and challenges were addressed collectively. We also learned the importance of being proactive in seeking help when needed.
•	DevOps as a Best Practice
This project demonstrated the power of DevOps tools and workflows. Automation through CI/CD pipelines reduced manual overhead and improved efficiency. Moving forward, we’ll continue to integrate these practices into future projects.
•	Balancing Learning and Execution
While it was exciting to explore new technologies, we realized the need to balance learning with execution. Choosing tools we were more familiar with, or allocating dedicated learning time earlier in the project, could have sped up development.

Overall, the recipe Web Application project was a valuable and enriching experience. While there were challenges along the way, the skills and lessons we gained far outweigh the difficulties. This project highlighted the importance of planning, communication, and a structured workflow, and it reinforced the value of continuous learning. Moving forward, we feel more confident in our ability to apply DevOps practices and collaborate effectively in professional settings.