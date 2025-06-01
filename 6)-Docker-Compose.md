## What is Docker Compose?

It is a tool, used for defining and running multi-container applications. 

## Installing Docker Compose

Already done! It comes included in Docker Desktop, so only Linux environments need to go through extra hoops.

## How it works.

All it needs is a YAML file, basically a sort of text file with a special layout, named `compose.yaml`, and placed within the directory you're working from.

![image](https://github.com/user-attachments/assets/5cf25c09-7476-4f43-9358-5bccb8175b8f)



To operate it:
  * Use any terminal
  * Orient the terminal into the directory in which you placed docker-compose.yml. 
     * `cd <file path>`, in the example below, I only needed to move one directory deeper. 
![image](https://github.com/user-attachments/assets/8d930378-7462-4728-a799-de27281aaab6)
     * Use `../` to move a directory up, or use File Explorer to copy the entire file path. If there are spaces in the file path, put the entire thing between "double quotes".
![image](https://github.com/user-attachments/assets/a920f667-af1c-4b21-b809-1873ac668706)




  * Use `docker compose up` to start the services, use `docker compose down` to stop and remove the services.