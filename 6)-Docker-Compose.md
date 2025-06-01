## What is Docker Compose?

It is a tool, used for defining and running multi-container applications. 

## Installing Docker Compose

Already done! It comes included in Docker Desktop, so only Linux environments need to go through extra hoops.

## How it works.

All it needs is a YAML file, basically a sort of text file with a special layout, named `compose.yaml`, and placed within the directory you're working from.

![image](https://github.com/user-attachments/assets/5cf25c09-7476-4f43-9358-5bccb8175b8f)



To operate it:
  * Use any terminal
  * Orient the terminal into the directory in which you placed docker-compose.yml. (`cd <file path>`)
  * Use `docker compose up` to start the services, use `docker compose down` to stop and remove the services.