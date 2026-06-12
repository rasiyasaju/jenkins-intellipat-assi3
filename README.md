Jenkins Assignment 3

Develop -> Test -> Prod


What happened in the pipeline:

Push to develop branch
          │
          ▼
 Jenkins Pipeline Triggered
          │
          ▼
 Deploy To Test Stage
          │
          ▼
 Copy files → /home/ubuntu/test-app
          │
          ▼
 SUCCESS
          │
          ▼
 Deploy To Prod Stage
          │
          ▼
 Copy files → /home/ubuntu/prod-app
          │
          ▼
 SUCCESS
