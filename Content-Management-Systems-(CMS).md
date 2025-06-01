## Introduction

CMS are tools that make it easy for users to change the content of a website without the need of technical skills (html/CSS/JavaScript, or any framework built around those).

In this example, I am going to use WordPress, simply because it's one of the most widely used examples out there.

## Installation
### Step 1: create an empty Wordpress container.
* Open Docker Desktop, and click on `>_ Terminal` at the bottom of the window.

![Screenshot 2025-05-31 110255](https://github.com/user-attachments/assets/01f9c9b9-2bd0-4a67-b8be-d139c9c0e19d)

* In it: write `docker run --name <custom_name> -p <local_port you'd want to use, 8080:80 is fine> -d wordpress`
      ( -d ="detach", which makes it run in the background, "wordpress" makes it a WordPress container)

![Screenshot 2025-05-31 110334](https://github.com/user-attachments/assets/6700fe4b-c167-4739-803a-410882b384a9)

* Once it's all done, you'll have the WordPress container listed in the Containers tab of Docker Desktop:

![Screenshot 2025-05-31 110538](https://github.com/user-attachments/assets/9448be26-9473-49ce-a2b9-f9e9534567e5)

* From here, you could already go to [localhost:8080](localhost:8080) and continue from there, but it'll quickly ask you for database details, so...
* Next step: include a database.
1. Open File Explorer, create a new folder somewhere, enter it, and rightclick -> New -> Text Document.
2. Make sure that you can see the file extensions, here's where they hid the option in Windows 11:

![image](https://github.com/user-attachments/assets/54dbea40-5a92-45c0-9e01-946757d53938)

3. Rename "New Text Document.txt" to "compose.yaml" (see [Docker Compose](https://github.com/Mark-van-B/IT-Landscape-UCLL-/wiki/6)-Docker-Compose)).
4. Open it with Visual Studio Code, and paste the following text into it. Don't forget to save (Ctrl+S) afterwards!

```version: '3.3'

services:
  wordpress:
    image: wordpress:latest
    ports:
      - "8000:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: user
      WORDPRESS_DB_PASSWORD: password
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress_data:/var/www/html

  db:
    image: mysql:5.7
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: user
      MYSQL_PASSWORD: password
      MYSQL_ROOT_PASSWORD: rootpassword
    volumes:
      - db_data:/var/lib/mysql

volumes:
  wordpress_data:
  db_data:
```
5. No, really, don't forget to save! (Ctrl+ S))
6. Open a Terminal (Right-click the Start Menu icon, choose "Run" from the menu, type `cmd` into it)

![image](https://github.com/user-attachments/assets/000684b8-166c-4753-a642-3c8421e894fc)

7. Orient it towards the folder of compose.yaml:
  * Right click compose.yaml in the file explorer, copy as path

![image](https://github.com/user-attachments/assets/5713fd32-021a-4e24-9208-005ad4175172)

  * Go back to the Terminal, type `cd `(with a space after it), and right click in the Terminal to paste the filepath.
  * then run `docker-compose up -d` (the -d is optional, but it makes things run in the background)

![Screenshot 2025-05-31 111622](https://github.com/user-attachments/assets/1321d399-3239-4a29-89a8-64f419baa0d8)



