I built the first CI pipeline for the team, this served as a template and was improved upon by the other team members. The CI pipeline was for the Production Workflow and had 3 jobs: Build, Test and Deploy. I initially implemented Deployment on my local server to ensure everything was running smoothly. It was here I discovered the necessary Dependencies (i.e. Golang 1.19 or later) needed to run the application.

I also wrote the scripts for installing Golang, Nginx, RabbitMQ and collaborated with the Team Lead to Install & Setup Postgres using a script. These scripts were used in the deploy job. I liaised with the Team Leads on the strategy for the Deployment on the Server since they had access. I suggested using GitHub runner but we all agreed on using a SSH Actions.

Troubleshooting of errors in deployment on the CI pipeline. Errors (Postgres Authentication Error) that occurred where tested on my local server and I offered ways of mitigating the error. Here, I had to make adjustments to config file. The Team Lead and I worked on this together. Monitoring the servers and alerting the team leads if they were down. I also helped in the Presentation of the CI Process to one of the mentors when the Team Lead was having Network Issues. He later joined and continued.

Finally, I made myself available as possible and was fully invested in each stage of the start and completion of the project.



